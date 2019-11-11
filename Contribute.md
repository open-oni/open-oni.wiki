We would love any and all contributions to Open ONI, be they words of
encouragement, issue reporting, questions, or collaboration.

## Use Open ONI

Regardless of whether or not you are interested in contributing directly to
Open ONI, if you are using it, please let us know and we will add you to the
[sites using Open ONI](https://github.com/open-oni/open-oni/wiki/Sites-Using-Open-ONI).

If you're just building a site that uses ONI, and you're not trying to
contribute to the code, download the latest tagged release from
[the Github releases page](https://github.com/open-oni/open-oni/releases).  You
can simply build your theme inside the project directly, and as long as you
don't override the core code, your theme will generally be able to drop into
new releases of Open ONI with only minor changes (e.g., when we upgrade
versions of Django).  Themes simply have to live in the `themes/` directory
under the project's root, and an example theme, `themes/default/`, is provided
as a starting point.  Additionally, the above-mentioned list of ONI adopters
includes links to a few sites' themes, which can be useful for researching your
own customizations.

Generally you shouldn't fork the repository to make your own site - this makes
it difficult to keep up with changes in ONI core.  If you feel like you can
only get something done by forking, please file an issue (or submit a PR!) so
we can improve ONI.  You can also override a lot of ONI's core behaviors
through Django [[Plugins]] rather than core overrides.

If you *have* forked the repository, you may find it beneficial to join us on
Slack and watch the repository so that you receive updates you may wish to
incorporate into your site.

## Develop With Us

There is a lot of work to be done on Open ONI. [Joining us on Slack](http://bit.ly/openoni-slack-signup) and [submitting issues](https://github.com/open-oni/open-oni/issues) are both great ways to get involved without diving into the code.

For those willing to write code, we adhere to our [development standards](https://github.com/open-oni/open-oni/wiki/Development-Standards) to keep us all on the same page. Remember to work with the `dev` branch for [submitting pull requests](https://github.com/open-oni/open-oni/pulls). You will likely want to start by reviewing the [[Docker]] page to help set up a development environment.

### Testing

    docker-compose -f test-compose.yml -p onitest up test

This will produce a lot of output and you'll have to scroll back to get read
test failure information, but it runs a test container setup that ensures your
development data will not be modified.

## Contact Us

- [Open ONI Slack](http://bit.ly/openoni-slack-signup)
- [Chronam Mailing List](http://listserv.loc.gov/archives/chronam-users.html)

For the Open ONI project we prefer to use Slack, but many of us are members of the Chronicling America mailing list as well. If you prefer not to reach us via these platforms, email Karin (kdalziel2 at unl.edu).
