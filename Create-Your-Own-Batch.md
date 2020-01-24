Creating a batch involves checking several boxes.

1. The batch must follow the [naming convention for batch names](#batch-names).
1. The batch should be in a [bagit file structure](#bagit-file-structure).
1. The batch data must follow the [NDNP file structure](#ndnp-file-structure).
1. The [XML files](#xml-files) must utilize relative links with a base from the LCCN number folder
1. A batch should have ["verified" XML files](#verified-xml) within it (however, this is not required)
1. [MARC record(s)](#marc-xml) should be available at the location identified in Open ONI for the LCCN(s) in the batch.

For a *very* in-depth explanation of batches, look at the [2017-2019 NDNP awardee tech notes](http://www.loc.gov/ndnp/guidelines/NDNP_201719TechNotes.pdf)

## Batch Names

Batches must be named in the following format (all lower case):

    batch_<institutional-code>_<batch-name>_ver<two-digit-version-number>

Example:

    batch_pst_isaac_ver01

The institutional code is a MARC Organization Code. If you choose to use a different institutional code, ensure that you are not potentially creating a collision with a real MARC Organization Code. Institutional codes currently supported by Open ONI are listed in [awardees.json](https://github.com/open-oni/open-oni/blob/dev/core/fixtures/awardees.json), also available in running applications at `/awardees/`.

The version number is the number of the version of the batch. It is always a two digit number with a leading zero added as necessary. See [NDNP File Structure version number](#versionnumber) for more information.

## Bagit File Structure

"BagIt is a hierarchical file packaging format designed to support disk-based storage and network transfer of arbitrary digital content. A "bag" consists of a "payload" (the arbitrary content) and "tags", which are metadata files intended to document the storage and transfer of the bag. A required tag file contains a manifest listing every file in the payload together with its corresponding checksum." (source [Wikipedia:BagIt](https://en.wikipedia.org/wiki/BagIt))

The National Digital Newspaper Program (NDNP), funded by National Endowment for the Humanities (NEH) and operated by the Library of Congress, specifies that the digitized files for use in the Chronicling America project should be "bagged" using the BagIt specification. There are several utilities in several languages on several platforms that can be used to create "bags" of digital content.

Here is a sample of a bag's basic file structure. Part of this file structure is repeated in the description of the [NDNP file structure](#ndnp-file-structure) which is enclosed within the Bagit file structure.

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

## NDNP File Structure

Current technical details of a National Digital Newspaper Program batch and it's files can be found by looking for "technical guidelines for awardees" at the Library of Congress National Digital Newspaper Program website [https://www.loc.gov/ndnp/]. The information provided here is an overview of the required elements necessary for a batch of content to be used within Open ONI while not necessarily being valid content to be selected for the LOC NDNP program (Chronicling America).

### NDNP Batch Layout

batch_[GRANTEECODE](#GRANTEECODE)_[BATCHNAME](#BATCHNAME)_ver[VERSIONNUMBER](#VERSIONNUMBER)/
* |-- bag-info.txt
* |-- bagit.txt (optional for open oni, reqired for transfer validation)
* |-- manifest-md5.txt (optional for open oni, required for transfer validation)
* |-- tagmanifest-md5.txt (optional for open oni, required for deep transfer validation)
* |d-- data/
 * |-- batch.xml
 * |-- batch_1.xml
 * |d-- [LCCN](#LCCN)/
   * |d-- [REELNUMBER](#REELNUMBER)/
      * |-- [REELNUMBER](#REELNUMBER).xml
      * |-- [REELNUMBER](#REELNUMBER)_1.xml
      * |-- [PPPP](#PPPP).jp2
      * |-- [PPPP](#PPPP).pdf
      * |-- [PPPP](#PPPP).xml
      * |d-- [YYYYMMDDEE](#YYYYMMDDEE)/
        * |-- [YYYYMMDDEE](#YYYYMMDDEE).xml
        * |-- [YYYYMMDDEE](#YYYYMMDDEE)_1.xml
        * |-- [PPPP](#PPPP).jp2
        * |-- [PPPP](#PPPP).pdf
        * |-- [PPPP](#PPPP).xml

### Variables

Where the following uppercase items are replaced/changed:
 * <a name="GRANTEECODE">GRANTEECODE</a> is the organization grantee code (the MARC Organization Code is used, complete list loaded by default for Open ONI can be found on the [Chronicling America Awardees page](http://chroniclingamerica.loc.gov/awardees/).) If you are creating your own grantee code, it is recommended that you use one that does not already exist to hopefully prevent the possibility of collisions later.
 * <a name="BATCHNAME">BATCHNAME</a> is the agreed upon name of the batch and should be in lowercase. The batch name is important to uniquely identify a set of titles and issues for loading.
 * <a name="VERSIONNUMBER">VERSIONNUMBER</a> is a sequence number of the version of the batch for use in tracking in attempts/changes in the batch. It should be a two digit number in the form of 01 or 02, etcetera. There should always be two digits (leading zero if necessary) and should always begin with 01 (not 00).
 * <a name="LCCN">LCCN</a> is a Library of Congress Call Number, it has a format requirement of ten characters, and older LCCNs may start with "sn". It must also correspond to a MARC Record that is valid at the endpoint specified by the Open ONI `MARC_RETRIEVAL_URLFORMAT` configuration setting.
 * <a name="REELNUMBER"></a>[REELNUMBER](XML-Files#REELNUMBERxml) is intended to match the microfilm reel number from which the issues came, however, we have yet to see anywhere that this links to that would cause difficulty in using an arbitrary reel number. For example, '001' or in University of Oregon's case, 'print' is used for all in-house "reel numbers".  Within each "print" reel, UO doesn't have any files, just issue directories by [date and edition](#YYYYMMDDEE).  If multiple reels are included in a single LCCN directory, they must be unique  (which would be required of a typical file system that would not permit two folders to have the same name in the same directory). These do _not_ need to be unique within the batch or across multiple batches.
 * <a name="YYYYMMDDEE"></a>YYYYMMDDEE 
   * YYYY = Four digit year
   * MM = Two digit month w/ leading zero in instances with a single digit.
   * DD = Two digit day w/ leading zero in instances with a single digit.
   * EE = Two digit edition number w/ leading zero on instances with a single digit. Numbering should begin at 01. I have only ever seen versions of 01 or 02, however, larger cities may have multiple editions on a given issue date.
 * <a name="PPPP"></a>PPPP is a four digit page number with leading zeros (as necessary). PPPP files exist inside of issue folders and inside of Reel Folders. Inside of Issue folders, they are: the individual pages, derivative images and metadata for the page. Inside of Reel folders, they are: the "target" pages to indicate page quality and other data for reference about the reel.

[Back to the NDNP File Structure Illustration](#ndnp-batch-layout)

### Files
* BagIt Bag Info
     This file is optional for Open ONI, however, it is required for proper transfer validation.
* BagIt.txt
     This file is optional for Open ONI, however, it is required for proper transfer validation.
* BagIt: manifest-md5.txt
     This file is optional for Open ONI, however, it is required for proper transfer validation.
* BagIt: tagmanifest-md5.txt
     This file is optional for Open ONI, however, it is required for proper deep transfer validation.
* XML Verification Files
    Verified XML files are identifiable with the "_1" suffix that is appended to the filename before the file extension. These are required by Open ONI. See [Verified XML](#verified-xml) for more information.
* Batch XML File
    This is required by Open ONI and provides basic information about which titles (including their relative paths) are included in the batch. See [batch XML](#batch) for more information.
* Reel XML File(s)
    This is required by Open ONI and provides information about which issues exist in the reel folder. If no issues exist directly in the reel folder, this file does not need to be present. If, for example, only targets/samples exist in the REEL folder, this file does not need to be present. See [REELNUMBER](#REELNUMBER) for more information.
* Issue XML File(s)
    This is required by Open ONI and provides information about which pages exist in the issue folder, their status and information about the issue itself. This file uses METS-ALTO. See [issue XML](#issue-xml) for more information.
* Page XML File(s)
    This is required by Open ONI and provides information about a single page in the issue. Information includes information constructed from OCR to locate the individual words on the page. This XML file uses ALTO-XML. See [page xml](#PPPP-xml-file) for more information.

## XML Files

XML Files are used throughout Open ONI to provide structural and metadata information about the batch.

### batch.xml
The batch XML files provide basic information about which titles are included within the batch. The batch can contain multiple issues of multiple titles. It can also contain partial issues of titles. This can be useful if a portion of a title will need to be loaded at a different time than the rest of the title. An example of this situation is when a portion of a title needs to be sent out for preservation activities. The remainder of the title could still be loaded. There are conventions within the issue XML files for identifying missing pages. If you have the need to provide information about missing pages, please see the official NDNP documentation.

### REELNUMBER.xml
The XML file that exists within and is named as the reel number within the title (snLCCN) folder can be referred to as a Reel XML File. The Reel XML File contains data about the target files in the reel folder.

### Issue XML
The Issue XML is identified with a YYYYMMDDVV.xml naming convention and exists in a folder of the same name within a Reel folder. This XML uses the METS-ALTO XML format for containing metadata about the issue and the pages contained in the issue.

### PPPP XML File
The PPPP.xml provides information in ALTO-XML format about an individual page (either the target pages in the reel folder or a page in an issue folder.

### Verified XML
Verified XML files are identifiable with the "_1" suffix that is prepended to the filename before the file extension. These are typically created in an NDNP batch with the DVV tool. For digital materials that are not a part of the NDNP program, the Verified XML files can be created by prefixing all major tags in the XML file with "ndnp:". While XML files that are generated by DVV will have a slightly different attribute order, and the major tags have an "ndnp:" prefix, the contents are otherwise the same. A comparison of a [batch.xml](https://github.com/open-oni/sample-data/blob/master/batch_mnhi_german_ver01/data/batch.xml) and [batch_1.xml](https://github.com/open-oni/sample-data/blob/master/batch_mnhi_german_ver01/data/batch_1.xml) can be made with one of the Open ONI sample data batches.

### MARC XML
MARC records are required for successful ingest into Open ONI. For batches which contain titles that have already been cataloged and/or included within the Library of Congress' National Digital Newspaper Program, without intervention, Open ONI will gather the MARC record based upon the Library of Congress Call Number (LCCN) from the [Chronicling America website](http://chroniclingamerica.loc.gov/data/word_coordinates/lccn/). However, if you are placing a title into your own Open ONI installation that does not have an LCCN or does not have an LCCN listed with the Chronicling America website (likely because it does not meet the criteria for ingestion there) there are alternatives. More information about loading fabricated MARC records is coming soon.