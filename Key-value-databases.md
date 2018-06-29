As wikipedia puts it: "A key–value database, or key–value store, is a data storage paradigm designed for storing, retrieving, and managing associative arrays, a data structure more commonly known today as a dictionaryor hash" (https://en.wikipedia.org/wiki/Key-value_database).

Or as stated in the introduction to Google's LevelDB README on GitHub, "The leveldb library provides a persistent key value store. Keys and values are arbitrary byte arrays. The keys are ordered within the key value store according to a user-specified comparator function." There are three basic operations only PUT (key, Value), GET (key), DELETE (key). Multiple changes can be made in an atomic operation, that is a transaction.

Some comparative benchmarking (which includes also one of the fastest SQL database, namely SQLite3) is available here: https://web.archive.org/web/20140809204443/http://symas.com/mdb/microbench/. Another benchmark here: http://www.lmdb.tech/bench/inmem/. A discussion of another benchmark is found here: https://symas.com/is-lmdb-a-leveldb-killer/.

The benchmarks show that LevelDB and LMDB (https://en.wikipedia.org/wiki/Lightning_Memory-Mapped_Database, https://www.slideshare.net/ldapcon/whats-new-in-openldap, https://symas.com/lmdb/, http://www.lmdb.tech/doc/starting.html, http://www.lmdb.tech/doc/). benchmarks are orders of amplitud better than the others for random reads.

It is therefore very interesting to store DICOM instances as lists of key-values when the use cases include uses from big data engines.