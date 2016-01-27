Preliminary analysis of every occurrence of "http" in the code:

ESSAYS_FEED: configurable; optional.  Useful for showing a blurb on the
newspaper title view, such as the blurb on the right here:
http://chroniclingamerica.loc.gov/lccn/sn83025287/.  Probably not configurable
in any meaningful way unless we mirror that data someplace we can rely on being
up all the time -- or mirror it into the repo in some way.

SOLR: configurable; required for the app to work

TOPICS_ROOT_URL: configurable; required.

`core/rdf.py`: Just RDF URIs, I'm pretty sure we aren't doing any vocab / term
fetching or anything

Various comments refer to a TRAC ticketing system hosted at rdc.lctl.gov - I
think we should fry these, as the system is either down or firewalled off

`core/test-data` has lots of loc.gov references.  I'm not actually sure how this
data is used....

Templates (core and example theme) sometimes include hard-coded URLs prefixed
with `http://{{host}}`.  These will need to go, as they force http and assume
the request host is always the same as a given URL (which won't necessarily be
true for images, for instance.  If we have to have these for some reason
(emails?), they need to be using settings to configure the preferred prefix, so
a user could say they want "https://site.gov/" to be the base path for
hard-coded links.  Opensearch URL might be a good example if it requires a
complete URL.

Opensearch XML uses loc URL, which is probably wrong.

`core/templates/reports/awardees.html` links to loc.gov for looking up an awardee
by org code - probably okay to keep?

`core/templates/reports/terms.html` has a variety of loc links defining new RDF
terms - probably okay to keep?

`core/templates/reports/ocr.html` uses loc for sample URL

`core/templates/reports/batches.xml` and other XML feeds use loc.gov for the
feed author URI

`core/templates/reports/batches.html` links "National Digital Newspaper Program"
to loc.gov.  Probably should be removed since Open ONI users won't necessarily
be NDNP participants.

Many templates refer to Chronicling America and have loc.gov URLs, such as the
about page, about api page, etc.  These pages will probably be rewritten or
removed, so don't need exhaustive research.

`core/title_pull.py` refers to worldcat and is used by the pull_titles command.
Important?  Useful?  No idea!

`core/middleware.py`: TooBusyMiddleware refers to LOC images in the response
HTML.  I'd love to kill this middleware entirely.

`core/batch_loader.py` uses chroniclingamerica.loc.gov to pull marc record if
title isn't found locally.

Many tests hit loc for various reasons - could we bundle the external data
instead, and fake the HTTP pull somehow?  Pulling from LoC could make tests
painfully slow.

`core/utils/utils.py` *and many others* use hard-coded "http://" just like many
templates.  Definitely need a setting for site's base URL.
`grep -r "http.*+\s*host" core/`.

<s>`core/views/reports.py` and `core/views/browse.py` both set a "profile_uri" but
never use it.  Kill this.</s>

`core/management/commands/reconcile.py` uses loc.gov to reconcile batches
against the live site.

`core/management/commands/update_sitemap.py` assumes the site is
chroniclingamerica.loc.gov

`conf/openoni-canonical.conf` has chroniclingamerica.loc.gov.  This is only a sample
apache file, but it would probably be better to put something there that's
clearly an example.

`conf/openoni.conf` rewrites `/share` to `loc.gov/share` ???
apache file, but it would probably be better to put something there that's
clearly an example.

`CHANGELOG.md` refers to the original project.  Do we want to maintain a
changelog?  If so, we should hold onto their stuff and add our own.  If not,
let's kill that file completely and not worry about it.