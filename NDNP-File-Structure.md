Current technical details of a National Digital Newspaper Program batch and it's files can be found by looking for "technical guidelines for awardees" at the Library of Congress National Digital Newspaper Program website [https://www.loc.gov/ndnp/]. The information provided here is an overview of the required elements necessary for a batch of content to be used within Open ONI while not necessarily being valid content to be selected for the LOC NDNP program (Chronicling America).

## NDNP Batch Layout:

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

## Variables
Where the following uppercase items are replaced/changed:
 * <a name="GRANTEECODE">GRANTEECODE</a> is the organization grantee code (the MARC Organization Code is used, complete list loaded by default for Open ONI can be found on the [Chronicling America Awardees page](http://chroniclingamerica.loc.gov/awardees/).) If you are creating your own grantee code, it is recommended that you use one that does not already exist to hopefully prevent the posibility of collisions later.  We recommend longer codes than are typically generated, such as "independencepubliclibrary", as that's highly unlikely to ever conflict.
 * <a name="BATCHNAME">BATCHNAME</a> is the agreed upon name of the batch and should be in lowercase. The batch name is important to uniquely identify a set of titles and issues for loading.
 * <a name="VERSIONNUMBER">VERSIONNUMBER</a> is a sequence number of the version of the batch for use in tracking in attempts/changes in the batch. It should be a two digit number in the form of 01 or 02, etcetera. There should always be two digits (leading zero if necessary) and should always begin with 01 (not 00).
 * <a name="LCCN">LCCN</a> is a Library of Congress Call Number, it has a format requirement of ten characters, and very often starts with "sn". It must also correspond to an LCCN that is valid on the server that is pointed to in the Open ONI configuration, it will work. This is commonly done within Open ONI and is a required part of the NDNP data structure.
 * <a name="REELNUMBER"></a>[REELNUMBER](XML-Files#REELNUMBERxml) seems to be unbound to any sort of "real" number. It is intended to match the microfilm reel number from which the issues came from, however, we have yet to see anywhere that this links to that would cause difficulty in using an arbitrary reel number. For example, '001' or in UO's case, 'print' is used for all in-house "reel numbers".  Within each "print" reel, UO doesn't have any files, just issue directories by [date and edition](#YYYYMMDDEE).  If multiple reels are included in a single LCCN directory, they must be unique  (which would be required of a typical file system that would not permit two folders to have the same name in the same directory). These do _not_ need to be unique within the batch or across multiple batches.
 * <a name="YYYYMMDDEE"></a>YYYYMMDDEE 
   * YYYY = Four digit year
   * MM = Two digit month w/ leading zero in instances with a single digit.
   * DD = Two digit day w/ leading zero in instances with a single digit.
   * EE = Two digit edition number w/ leading zero on instances with a single digit. Numbering should begin at 01. I have only ever seen versions of 01 or 02, however, larger cities may have multiple editions on a given issue date.
 * <a name="PPPP"></a>PPPP is a four digit page number with leading zeros (as necessary). PPPP files exist inside of issue folders and inside of Reel Folders. Inside of Issue folders, they are: the individual pages, derivative images and metadata for the page. Inside of Reel folders, they are: the "target" pages to indicate page quality and other data for reference about the reel.

[Back to the NDNP File Structure Illustration](#ndnp-batch-layout)

## Files
* BagIt Bag Info
     This file is optional for open oni, however, it is required for proper transfer validation.
* BagIt.txt
     This file is optional for open oni, however, it is required for proper transfer validation.
* BagIt: manifest-md5.txt
     This file is optional for open oni, however, it is required for proper transfer validation.
* BagIt: tagmanifest-md5.txt
     This file is optional for open oni, however, it is required for proper deep transfer validation.
* XML Verification Files
    Verified XML files are identifiable with the "_1" suffix that is appended to the filename before the file extension. These are required by Open ONI. See XML-Files#verified-xml for more information.
* Batch XML File
    This is required by Open ONI and provides basic information about which titles (including their relative paths) are included in the batch. See XML-Files#batch for more information.
* Reel XML File(s)
    This is required by Open ONI and provides information about which issues exist in the reel folder. If no issues exist directly in the reel folder, this file does not need to be present. If, for example, only targets/samples exist in the REEL folder, this file does not need to be present. See XML-Files#REELNUMBER for more information.
* Issue XML File(s)
    This is required by Open ONI and provides information about which pages exist in the issue folder, their status and information about the issue itself. This file uses METS-ALTO. See XML-Files#issue for more information.
* Page XML File(s)
    This is required by Open ONI and provides information about a single page in the issue. Information includes information constructed from OCR to locate the individual words on the page. This XML file uses ALTO-XML. See XML-Files#page for more information.