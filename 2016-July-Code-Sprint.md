## 2016 July Code Sprint

### Participants

- Karin Dalziel (UNL)
- Jessica Dussault (UNL)
- Jeremy Echols (UO)
- Andrew Gearhart (PSU)
- Linda Sato (UO)
- Greg Tunink (UNL)

### Work

#### Docker and Documentation
- docker script work (dev, clean, etc)
- moved around documentation from README to wiki
- django-admin vs manage for docker script
- added license
- worked on using docker-compose
- Improved wiki documentation for ONI configuration and Docker use

#### General Code Improvements / Bug Fixes
- put in {{ BASE_URL }} instead of hardcoded
- fixed broken page printing
- configurable features like project name, site url, etc
- cleared out a bunch of JS that is deprecated
- got rid of bbq.js by rewriting some functionality
- removed topics from db, ui, etc
- openoni-canonical.conf
- consolidating logging (both in app and via docker)
- switched out deprecated REQUEST methods
- created copyright feature per page of an lccn
- fixed broken and sparse title search results filters
- put advanced search into forms.py
- basic filtering for page search results
- renamed index.py -> solr_index.py + minor refactoring in file
- got the X unfilters on search results working again
- api fix and removing image code we don't need

#### Metadata
- created a spiderer to get marc records from LoC
- can toggle between LoC and github page to get marc records

#### Theming
- came up with block organization strategy and implemented
- trimmed down core and put styling / overwrites into default theme
- created Nebraska theme that plugs into core
- redesigned advanced search and implemented
- pulls header / footer out of include into blocks for easier overwriting
- city dropdown in header for search filter

#### Django Update Related
- updated to using django migrations
- migrations import fixtures
- moved around files / directories to reflect django conventions
- removed several requirements, updated others
- removed celery and related databases, replaced with cron job
- removed requirement of graphicsmagick

#### Testing
- separated out test only fixtures
- fixed tests for updated django + ENV problems
- added test coverage tool
- started adding solr_index tests until discovering that the tests use
    the production / development solr....so we need to fix that

#### Plugins
- map plugin which requires user input for lat / long, but customizable appearance
- featured content plugin which will use random pages if no specific pages configured

