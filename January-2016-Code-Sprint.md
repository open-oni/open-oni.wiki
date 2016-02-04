## Communication

The Open-Oni slack channel is here: https://open-oni.slack.com

You need to be invited to be a member, please email Karin at kdalziel@unl.edu if you're not on there.

During the code sprint we will have a daily "stand up" at 11am Pacific, 12pm Mountain, 1pm Central, 2pm Eastern

## Meetings

Open-ONI sprint planning:  
Friday January 15 @ 11am Pacific (12pm Mountain, 1pm Central, 2pm Eastern)    
[[2016-01-15 Sprint Planning Agenda]]

Open ONI Wrap up call  
[[2016-02-4 Sprint wrap up call]]

## Issue Tracking

The main issues tracking for the code sprint will be at waffle.io: 

[open-oni Jan 2016 Code Sprint Issues](https://waffle.io/open-oni/open-oni?milestone=0%20January%202016%20Code%20Sprint)

(after the code sprint, I move all issues back to Milestone 1, so check here for remaining issues:

[open ONI Milestone 1 issues](https://waffle.io/open-oni/open-oni?milestone=1%20Minimum%20viable%20product)

The columns are: 

- **Backlog**​ leaving some stuff here till dependencies are done 
- **Questions**​ for anything people have a question on
- **Ready**​ Most stuff is here, but I have not prioritized
- ​**In Progress**​ Move issues you are working on here. You can also do this automatically using [Waffle.io auto tracking](https://github.com/waffleio/waffle.io/wiki/Recommended-Workflow-Using-Pull-Requests-&-Automatic-Work-Tracking)
- **Check**​ Move things here if you'd like someone to check it
- **Done**​ Move things here when done

Note that this link takes you to a view that selects the "0 January 2016 Code Sprint" milestone, which I created specifically for this code sprint. There are a few items left in the "1 Minimum viable product" milestone which we will get to if there is time. 

## Docker instructions

[OS X Setup](https://github.com/open-oni/open-oni/wiki/Docker-Setup-OS-X)

### Labels

I have created several labels to help people who might be interested in helping out. The most important are probably "tech" and "non-tech," so you can filter by what you are able to do. The non-tech labeled items are things that someone with no programming skills can accomplish. 

I have also labeled items team-nebraska that we're planning on handling here at Nebraska. I encourage others to make their own team labels if it's useful!

## Participants

Please add your name here if you are participating in the code sprint!

* Karin Dalziel, Nebraska
* Linda Sato, Oregon
* Jeremy Echols, Oregon
* Jessica Dussault, Nebraska
* Greg Tunink, Nebraska
* Andrew Gearhart, Pennsylvania State University
* Linda Klimczyk, PSU
* Chuck Henry, New York

## Results

* Refined docker setup and improved instructions
    * Persistent data for mysql / solr containers
    * Add SELinux flags to volume mounts
    * Startup script to create containers
        * Fix Apache PID file from crashing openoni-dev container immediately
        * Add check for whether MySQL running yet before proceeding
    * Separate and override settings for development environment
        * Update and use openoni MySQL config within container
            * Add dev override file with settings targeting 2GB system
* Renamed chronam to open-oni throughout the code
* Got all tests passing
* Removed flickr code
* Removed all essay-related code to simplify external http hits
* Base Theme created
    * Cleaned up the theme and removed some dependencies
    * changed code from bootstrap 2 -> bootstrap 3 and reorganized the code
    * Some outstanding issues, marked in the tracker
    * Removed carousel
    * Added city / county to titles age
    * Browse by date added, openoni_issues renamed openoni_title_issues
* Bug fixes from existing chronam
    * Advanced date searching
    * Search by language (not OCR, but page identifier)
    * Fixed: loading a batch twice deleted the batch instead of just throwing an error
* Identified problem areas
    * PIL python library abandoned; Replaced by Pillow
    * bbq js no longer supported, not compatible with newer jqueries
        * fix search results filters
        * page views use bbq to determine fullscreen, etc
    * Documented settings and made them easier to manage and override
* Made new repository for demo batches (two currently in there)
* Decided on nomenclature: 
    * openoni for the project slug most everywhere, except in the few places (github) it is open-oni
    * for documentation, etc, use the full name "Open Online Newspaper Initiative" or "Open ONI"