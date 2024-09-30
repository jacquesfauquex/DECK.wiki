# eDCKV file system and PACS

## concurrency
Objects of a same study may be received by concurrent processes. We avoid dealing with this problem from within the parser. Instead we create **separate spaces** within the file system and **a two-layers process orchestration**:
- base layer: parser processes which dump their results in new dirs inside their respective spaces and make them visible at the finalization of each task
- upper layer: an unique asynchronous process scans the file system to:
   - finds new visible files, 
   - checks if a corresponding study instance uid folder exists:
      - if true, merges the contents of the new dir
      - if false, renames the new dir

The base layer processes write in /processes/processNumber/

The upper layer process writes in /repository/

Such a repository is designed for use by a PACS as is. The PACS would index filter data of studies (and series thereof) into a database, and build serialization services.

An important aspect of the design is the split of the study beween various categories written to separate files of a root directory:
- The directory names (this is in fact a directory of directory) are meaningful: StudyDate/StudyInstanceUID/
- The file names are meaningful too: 
   - they start with the one of the letters 'e', 's', 'p', 'i', 'n', 'c', 'f', 'h', 'o', depending on the category. 
   - followed by the 8 bytes of the first prefix of the contents,
   - followed by '_'
   - followed by 32 bytes of BLAKE3 hash
   - followed by the suffix .dckv

If there is no key value corresponding to a category, there shall be no file for it.

## structure of a file

The file is a sequence of key-value with format:
- 1 byte: length of the key (kl). This length includes the prefix length.
- kl bytes: the key
- 4 bytes: length of the value (vl)
- vl bytes: the value

All the keys of an instance are in ascending order, without any bytes  before, between or after them. 


## benefits of this design
- posibility to read only the necesary files (for instance, p can be overlooked in most situations)
- possible coexistence of native and compressed versions with one copy of the common metadata only
- the BLAKE3 hash in the name allows to compare two copies of a file without reading it. For instance the .e file is present in every instances but needs to be stored only once. If the hash of two files with a same prefix don't correspond, there shall be a problem of integrity to be solved. This also allows to verify the integrity of the contents, if necesary

