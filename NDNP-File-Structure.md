Current technical details of a National Digital Newspaper Program batch and it's files can be found by looking for "technical guidelines for awardees" at the Library of Congress National Digital Newspaper Program website [https://www.loc.gov/ndnp/]. The information provided here is an overview of the required elements necessary for a batch of content to be used within Open ONI while not necessarily being valid content to be selected for the LOC NDNP program (Chronicling America).

The layout of an NDNP Batch:

batch_GRANTEECODE_BATCHNAME_verVERSIONNUMBER/
* |-- bag-info.txt (optional for open oni, required for transfer validation)
* |-- bagit.txt (optional for open oni, reqired for transfer validation)
* |-- manifest-md5.txt (optional for open oni, required for transfer validation)
* |-- tagmanifest-md5.txt (optional for open oni, required for deep transfer validation)
* |-- data/
 *    |-- batch.xml
 *    |-- batch_1.xml
   *       \-- snLCCN/
   *          \-- REELNUMBER/
    *             |-- REELNUMBER.xml
    *             |-- REELNUMBER_1.xml
    *             \-- YYYYMMDDVV /
    *                 |-- YYYYMMDDVV.xml
    *                 |-- YYYYMMDDVV_1.xml
    *                 |-- PPPP.jp2
    *                 |-- PPPP.pdf
    *                 |-- PPPP.xml


    batch_GRANTEECODE_BATCHNAME_verVERSIONNUMBER/
    |-- bag-info.txt (optional for open oni, required for transfer validation)
    |-- bagit.txt (optional for open oni, reqired for transfer validation)
    |-- manifest-md5.txt (optional for open oni, required for transfer validation)
    |-- tagmanifest-md5.txt (optional for open oni, required for deep transfer validation)
    |-- data/
        |-- batch.xml
        |-- batch_1.xml
        \-- snLCCN/
            \-- REELNUMBER/
                |-- REELNUMBER.xml
                |-- REELNUMBER_1.xml
                \-- YYYYMMDDVV /
                    |-- YYYYMMDDVV.xml
                    |-- YYYYMMDDVV_1.xml
                    |-- PPPP.jp2
                    |-- PPPP.pdf
                    |-- PPPP.xml

## Variables
Where the following uppercase items are replaced/changed:
 * [GRANTEECODE](#GRANTEECODE) is the organization grantee code (the MARC Organization Code is used, complete list loaded by default for Open ONI can be found on the [Chronicling America Awardees page](http://chroniclingamerica.loc.gov/awardees/).)
 * BATCHNAME is the agreed upon name of the batch
 * VERSIONNUMBER is a sequence number of the version of the batch for use in tracking in attempts/changes in the batch. It should be a two digit number in the form of 01 or 02, etc
 * LCCN is a Library of Congress Call Number, it has a format requirement, but as long as the server that is pointed to in the Open ONI configuration has a listing for the number, it will work.
 * [REELNUMBER](XML-Files#REELNUMBERxml) seems to be unbound to any sort of "real" number... I have yet to see anything that makes this into something that has a real-world implication.
 * YYYYMMDDVV Year Month Day VV = Two digit version number w/ leading zero on instances with a single digit.
 * PPPP is a four digit page number with leading zeros.
With regard to the _1 "verification" files, these only require tags to be adjusted to ndnp:tagname. This should be easy enough to duplicate the file and do a find and replace on the files. These are required by Open ONI. You can see an example of these in the sample files repository for Open ONI.
 * https://github.com/open-oni/sample-data/blob/master/batch_mnhi_german_ver01/data/batch.xml
 * https://github.com/open-oni/sample-data/blob/master/batch_mnhi_german_ver01/data/batch_1.xml