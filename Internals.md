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