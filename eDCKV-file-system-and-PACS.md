# eDCKV file system and PACS

## concurrency
Objects of a same study may be received by concurrent processes. We avoid dealing with this problem from within the parser. Instead we create **separate spaces** within the file system and **a two-layers process orchestration**:
- base layer: parser processes which dump their results in new dirs inside their respective spaces and make them visible at the finalization of each task. The spaces follow the syntactical path /processes/processnumber/
- upper layer: an unique asynchronous process scans the file system:
   - finds new visible files, 
   - checks if a corresponding study instance uid folder exists in /repository/studydate/studyiuid/:
      - if true, merges the contents of the new dir
      - if false, renames the new dir for it to belong to the repository space.

Such a repository is designed for use as is by a PACS. The PACS would index specific filter metadata of studies (and series thereof) into a database, and build serialization services.

Another important aspect of the design, specific for PACS efficiency, is the split of the study beween various categories written to separate files of the study root directory:
- The directory names (this is in fact a directory of directory) are meaningful: studyDate/studyiuid/
- The file names are meaningful too: 
   - they start with the 8 bytes of the first prefix of the contents,
   - '.' (dot)
   - followed by 32 bytes of BLAKE3 hash ( https://github.com/BLAKE3-team/BLAKE3 )

If there is no key value corresponding to a category, there shall be no file for it.

## structure of a file

The file is a sequence of key-value with format:
- 1 byte: length of the key KL. This length includes the prefix length.
- KL bytes: the key
- 4 bytes: length of the value VL
- VL bytes: the value

All the keys of an instance are in ascending order, without any bytes  before, between or after them. 

At the end of the file, there is a zero (as key length) to signify that the end of the file has been reached.


## benefits of this design for a PACS

- possibility to read only the necessary files (for instance, p can be overlooked in most situations)
- coexistence of native and compressed versions with one copy of the common metadata only
- the BLAKE3 hash in the name allows to compare two copies of a file without reading it. For instance the e file is present in every instances but needs to be stored only once. If the hash of two files with a same prefix don't correspond, there shall be a problem of integrity to be solved.

## parser task and visibility

For each category, the parser reserves a buffer of 0xFFFF bytes, where to append key values until it is full or the end of the instance has been reached. In the first case, the buffer is dumped to file and emptied before starting to fill it in again.

The final path in the repository shall be studydate/studyiuid. studydate (0006,0020) is an attribute that should exist but can be left empty (type 2). In case it is empty, we use reception date instead. studyiuid (0020,000d) is compulsory. The buffer of a category may overflow before studyiuid is known. This implies the eventual use of a temporary name which does not reflect the final name.

While parsing, sopiuid is always available.

Based on these observations, two or three paths will be used for a same instance, depending on if it requires dumps of the buffer before knowing the studyiuid.

- When this occurs, the first name for the file is /processes/processnumber/.sopinstanceuid_prefix
- When the parsing of the instance culminates, it is written to /processes/processnumber/studydate/.studyiuid/prefix.blake3hash. If there was intermediate dumps, the intermediate file shall be renamed before the last dump.
- When the writing is finished, the file is renamed /processes/processnumber/studydate/studyiuid/prefix.blake3hash.
- When the upper process finds /processes/processnumber/studydate/studyiuid, it shall 
   - move its prefix.blake3hash contents to /repository/studydate/studyiuid/prefix.blake3hash 
   - or remove it if prefix.blake3hash already exists
   - or generate a conflict to be solved if prefix corresponds but not blake3hash.

### shrinkeage of studydate and studyiuid

For file system resources optimization, we use b64uid shrinkage of studydate and studyiuid (https://github.com/jacquesfauquex/b64uid).

Studydate century and milenial are trimmed

In the case of reception date use, we append '.00.00' to the date 
