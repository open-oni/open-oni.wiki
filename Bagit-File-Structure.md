Bagit File Packaging Format

"BagIt is a hierarchical file packaging format designed to support disk-based storage and network transfer of arbitrary digital content. A "bag" consists of a "payload" (the arbitrary content) and "tags", which are metadata files intended to document the storage and transfer of the bag. A required tag file contains a manifest listing every file in the payload together with its corresponding checksum." (source [Wikipedia:BagIt](https://en.wikipedia.org/wiki/BagIt))

The National Digital Newspaper Program (NDNP), funded by National Endowment for the Humanities (NEH) and operated by the Library of Congress, specifies that the digitized files for use in the Chronicling America project should be "bagged" using the BagIt specification. There are several utilities in several languages on several platforms that can be used to create "bags" of digital content.

Here is a sample of a bag's basic file structure. Part of this file structure is repeated in the description of the [NDNP file structure](NDNP-file-structure) which is enclosed within the Bagit file structure.

    myfirstbag/
    |-- data
    |   \-- <BAG-CONTENTS>
    |-- manifest-md5.txt
    |     49afbd86a1ca9f34b677a3f09655eae9 data/27613-h/images/q172.png
          ^--- md5 checksum of file        ^--- relative path to file
    |     408ad21d50cef31da4df6d9ed81b01a7 data/27613-h/images/q172.txt
    \-- bagit.txt
          BagIt-Version: 0.97
          Tag-File-Character-Encoding: UTF-8