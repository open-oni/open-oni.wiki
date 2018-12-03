Dev-Standards
=============

Coding standards and developmental best practices for Open ONI development

Language Notes:

- "Use" is a positive instruction, equivalent to "must use".
- "Prefer" indicates a better option and its alternative to watch out for.
- "Avoid" means don't do it unless you have good reason.
- "Don't" means there's never a good reason.

General Practices
------------------

### Style Guidelines

1. In old code, prefer to use consistent code standards to what's already in the file
1. In new code, use [Django coding standards](https://docs.djangoproject.com/en/1.8/internals/contributing/writing-code/coding-style/)
1. Don't mix style fixes with other changes
1. Don't rewrite entire files to fix style without communicating to the team (this can result in VERY painful merging)
1. Use unix-style line endings
1. Use a newline at the end of the file
1. Don't leave trailing whitespace

#### Documentation

1. Try to document every method using block comments
    - Prefer docstring-style comments for easier automatic documentation
1. Avoid inline comments

### Source Control

1. Use Git and github for source control
1. Use commit messages that follow the conventions here whenever possible: http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html
1. Use [semantic versioning](http://semver.org/) for tags
    - Release notes should include summary of new features and breaking changes

#### Feature Branches

1. Do work in feature branches, named with a prefix 'feature/[branch-name]'
1. Publish feature branches to the GitHub repository when:
    - Collaboratively developing the feature
    - Seeking code review in advance of a pull request
    - Sharing the feature externally
    - If your code isn't going to be useful or meaningful to others,
    clean it up first
1. Send pull requests to merge features to `dev`
1. Delete branches when they are fully merged and no longer needed
1. Developers will collaborate to merge additions to `dev` into `master` for releases

#### Pull Requests & Merging

1. Keep pull requests clean:
    - Retain 'milestone' commits, representing substantial peices of work
    - Squash minor and personal workflow commits into milestones
1. Pull requests are subject to review. Someone other than you must merge them
1. Let CI finish before merging a pull request

### Security

1. Prefer environment variables for storing confidential information (database
  passwords, session secrets, etc)
1. When configuration files are required:
    - Do provide an example config
    - Use .gitignore to ensure the true config is not in source control
    - Prefer production config setup via automatic deploys, not manually copying files
