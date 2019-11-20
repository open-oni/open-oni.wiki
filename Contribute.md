We would love any and all contributions to Open ONI, be they words of
encouragement, issue reporting, questions, or collaboration.

## Develop With Us

There is a lot of work to be done on Open ONI. [Joining us on Slack](http://bit.ly/openoni-slack-signup) and [submitting issues](https://github.com/open-oni/open-oni/issues) are both great ways to get involved without diving into the code.

For those willing to write code, we adhere to our
[development standards](https://github.com/open-oni/open-oni/wiki/Development-Standards)
to keep us all on the same page.

You should start by reviewing the [[Docker]] and [[Docker Examples]] pages to
help set up a development environment.

### Workflow

**Important**: all features should be based on the `dev` branch!
We use a loose [gitflow-like](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)
branching strategy, and master is meant to always be production-ready.  Only
*major* bug fixes (such as security issues) should be applied directly to the
master branch.

First, fork the [Open ONI repository](https://github.com/open-oni/open-oni) in
github so you have rights to push code.  Then clone it, check out dev, create a
feature branch, and do your work:

```bash
git clone https://github.com/<your github namespace>/open-oni.git
cd open-oni
git checkout dev
git checkout -b feature/my-awesome-oni-thing
```

When you're ready, push up your code and
[submit a pull request](https://github.com/open-oni/open-oni/pulls).
**Make sure** the pull request is against the `dev` branch, *not master*.

### Testing

    docker-compose -f test-compose.yml -p onitest up test

This will produce a lot of output and you'll have to scroll back to get read
test failure information, but it runs a test container setup that ensures your
development data will not be modified.
