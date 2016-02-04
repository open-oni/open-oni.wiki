## Agenda

### Status

I have moved all issues back to Milestone 1, including the new ones we created: 

[Github openoni milestone 1 issues](https://github.com/open-oni/open-oni/issues?q=is%3Aopen+is%3Aissue)

[What we accomplished during the code sprint](https://github.com/open-oni/open-oni/wiki/January-2016-Code-Sprint#results)

As is expected from a first code sprint, we created a lot of new issues in addition to closing some old ones, and ran into some unexpected problems that prolonged issues. 

### Image Server

One of the big problems I encountered during the code sprint was the slowness of the built in image server. Even when I boosted my VM to as much memory and CPU power as I could give it (on my very new Macbook Pro) whenever I had to develop on a page with images it was painfully slow. 

Jeremy has a branch in which he has ripped out the image server code and replaced it with RAIS. I was able to get this running on my computer, and it is much better.

So, questions:

* Should we drop the internal image code, in favor of shipping with RAIS and IIIF support?  
**Answer** = Yes. Participants agreed to merge Jeremy's branch for more optimal image delivery. Once we figure out IIIF, RIAS can then be substituted with any image server if need be. Plus, original image code can always be added back in later if need be.
    * Could Ed's time be spent partially on this?  
**Answer** = Yes. Ed will begin working next week.
* Will this impact other's adoption of open oni?

### Theme

Karin spent time on the base theme, but there are a lot of unresolved issues. She will be chipping away at this over the next few months when she can, so that hopefully all the outstanding theme related issues will be resolved by the next code sprint. 

### Next code sprint

* Possible months for Neb: June, July, but we are waiting on some grant timelines
* Nebrasaka will likely be doing some "mini sprints" when we can fit them in  
**Next steps** = Sheila will be sending out a poll inquiring about sprint dates in June, July and August, so stay tuned for that. 





