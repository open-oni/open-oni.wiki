**Open Online Newspaper Initiative (Open ONI)** is a community-maintained project forked from [chronam](https://github.com/LibraryOfCongress/chronam), the [Django](http://djangoproject.com/) application the Library of Congress used to make [Chronicling America](http://chroniclingamerica.loc.gov/). Chronicling America makes millions of pages of historic American newspapers that have been digitized by the [National Digital Newspaper Program (NDNP)](http://www.loc.gov/ndnp/) browsable and searchable on the web. With Open ONI, we aim to enable individual state and library-based newspaper collections to provide the same capabilities and develop common features and improvements.

See the list of [[sites using Open ONI]] to view websites powered by Open ONI.

A little bit of background is needed to understand why this software is being made available.
NDNP is actually a partnership between the Library of Congress, the
[National Endowment for the Humanities (NEH)](http://www.neh.gov), and
cultural heritage organizations
([awardees](http://chroniclingamerica.loc.gov/awardees/)) across the
United States who have applied for grants to help digitize newspapers
in their state. Awardees digitize newspaper microfilm according
to a set of [specifications](http://www.loc.gov/ndnp/guidelines/)
and then ship the data back to the Library of Congress where it is
loaded into Chronicling America.

Awardee institutions are able to use this public domain data however
they want, including creating their own websites that highlight their
newspaper content in the local context of their own collections. The idea of
making Open ONI available here on GitHub is to provide a technical option to
these awardees and other interested parties who want to make their own websites
of NDNP newspaper content available. Open ONI provides a core set of functionality
for loading, modeling and indexing [NDNP data](http://chroniclingamerica.loc.gov/data/batches/), while allowing developers to customize the look and feel of the website to suit the needs of any organization.