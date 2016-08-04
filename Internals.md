**NOTE:** Nothing inside this document has been implemented yet, please read it as a work in progress technical specification. Also note that this document is currently being written and the final product may be very different

## Overview

A rusticsearch index is divided up into fields, a field can either be "indexed",
"stored" or both.

Indexed fields are divided up into a set of byte-strings called tokens. These
tokens are then stored in an inverted index.

Stored fields have their values stored in a column-based store.

The documents in the index will be divided into blocks of up to 65536 documents.
Blocks are immutable but they can be merged into new blocks.

## How rusticsearch executes queries

Rusticsearch runs queries in three phases: "boolean retrieval", "scoring" and
"collection and presentation".

The index is partitioned into blocks of up to 65536 blocks. If multiple blocks
exist in the index, the "boolean retrieval" and "scoring" phases are done
individually for each block.

### The "boolean retrieval" phase

The boolean retrieval phase performs a simple but fast boolean query against the
inverted index. It loads the postings lists for a set of terms and combines
them with boolean logic.

Firstly the query is converted into a plain boolean query (by removing any
scoring functions/scripts). Then, a planner works out the best order to load and
combine the postings lists.

For example, to perform the following query "hello AND (world OR everyone)" the
following actions will be performed:

 - The postings lists for "world" and "everyone" are loaded
 - A bitwise OR operation is performed across the two postings lists, combining them into one
 - The postings list for "hello" is be loaded
 - A bitwise AND operation is performed across the combined "world everyone" and the "hello" postings lists combining them into one

That postings list is then combined with an internal "deleted docs" list using
and AND NOT bitwise operation to remove any deleted rows from the results.

All of the doc ids in the final postings list are then passed to the "scoring" phase.

### The "scoring" phase

The scoring phase takes the list of doc ids that matched the boolean query and
calculates the score for each one.

Firstly, a scoring function is derived from the query. Then, any stored fields
that are required by the scoring function are loaded in to memory, using a memory
layout optimised for SIMD instructions. The scoring function may be JIT compiled
and run against 8 documents at a time (if AVX2 is available).

The scored doc ids are then passed to the "collection and presentation". Doc ids
with a score of 0 or less are discarded.

### The "collection and presentation" phase

The final phase is to collect, sort, aggregate and present the results. Stored
fields may be pulled in here if they are required for sorting, aggregations or
showing in the search results. Pagination and highlighting are performed here too.

## How rustricsearch stores data

The data storage is made up of layers. At the base there is a key-value store.
On top of the KV store there is a column data store, dictionaries and counters.
On top of all that, the search index is implemented.

### Key-value store

At the bottom of the stack is a key value store. By default, Rusticsearch uses
RocksDB.

The key value store is responsible for durability and concurrency-control.

It provides the following methods:

#### put(key, value)

Writes the value of the specified key, replacing the current value if one exists

#### get(key) -> value

Reads the value of the specified key.

#### delete(key)

Removes the specified key.

#### merge(key, value)

Performs a read, modify, operation on the specified key. The operation performed
depends on the type of the key.

For counters, this will just add the value to the existing value if it exists.
If the key doesn't exist, it just writes the value as it is.
See [Counters](#counters)

For data columns, this concatenates the value to the end of the existing value.
See [Column store](#column-store)

### Counters

In the index, we need a way to keep count of things such as the number of docs
in the index.

The counters module implements an interface on top of the key-value store for
manipulating and viewing counters. Rach counter is stored as a key prefixed with
'c'. The values are i64's (the endianness is specified in index settings and
defaults to the platforms endianness).

It provides the following methods:

#### counter_get(key) -> count

Calls get('c' + key) and converts the value to an integer.

#### counter_increment(key, n)

Calls merge('c' + key, n). Which adds n to the counter, creating the counter if
it doesn't exist

#### counter_decrement(key, n)

Calls merge('c' + key, -n). Which subtracts n to the counter, creating the counter if
it doesn't exist

### Column store

The postings lists and stored fields are stored in the column store. Each column is
divided into blocks of up to 65536 documents.

It provides the following methods:

*Note:* block_id is a u32 encoded in big-endian format

#### block_get(column, block_id) -> block

Calls get('b/{column}/{block_id}'), loading the block into memory

#### block_put(column, block_id, block)

Calls put('b/{column}/{block_id}'), storing a new block. This should not be used
if the block already exists.

#### block_delete(column, block_id)

Calls delete('b/{column}/{block_id}'), removing a block. This is only used by the
compaction system.

#### Column types

The following column types are supported:

TODO think about this some more

#### bit

Bit columns are stored as a roaring bitmap block encoded and stored in a single
key. They are used for postings lists and field-presence lists. These columns
are used by the "boolean retrieval" query phase.

#### sparse i64

A sparse array of i64s. These columns have two underlying keys a "bit" column to
tell which documents have the field and a compacted list of i64s.

For example, say we have 4 documents, of which only two have values:

    docs = [None, 123, None, 321]

 This will be encoded as the following two physical columns:

    is_present = [0, 1, 0, 1]
    values = [123, 321]

#### multi-value i64

This extends the sparse i64 column type by allowing multiple values to be
inserted for a single column. This is implemented by adding an additional
physical bit column, with a bit for each value, that tells us whether a
particular value is at the beginning of a new document (1) or part of the
previous one (0).

Let's take the above example, but add an extra value to the second key:

    docs = [None, [123, 100], None, [321]]

This will be encoded as the following three physical columns:

    is_present = [0, 1, 0, 1]
    values = [123, 100, 321]
    new_doc = [1, 0, 1]

### Dictionaries

Two dictionaries are stored directly in the key-value store with prefixes:

#### The vocabulary

This is a dictionary of all terms to their corresponding term ids. The term ids
are used for finding the postings lists.

All keys in the vocabulary are prefixed with 'v'

#### The primary key index

This is a mapping of primary keys to (block_id, doc_id) tuples.

As documents are copied when updated, the primary key is the authoritive source
of what is the current version of the document.

All keys in the primary key index are prefixed with 'k'

## How rusticsearch modifies the indexed data

Rusticsearch always reindexes a new copy of the entire document whenever it
changes.

The primary key index is used to find to the current version of the document.
A list of deleted documents is stored in an in-memory bit set, this bitset is
used by the "boolean retrieval" phase while querying to make sure deleted
content is excluded from search.

Data is always inserted into a new block. Small blocks are later combined into
bigger ones during a "compaction" background process but it is recommended to
bulk insert content where possible so queries don't get a performance impact
until the next compaction.

### Two phase indexing

Indexing/updating content is done in two phases. The first phase inserts the new
data into the index. The second phase updates the primary key index to activate
the new versions of the documents

### Compaction

Periodically, blocks will be merged to form bigger blocks. This process will also
purge any deleted documents from the index.
