<!--
   This document utilizes semantic linefeeds:
   http://rhodesmill.org/brandon/2012/one-sentence-per-line/
-->

This document explains
the failures and warnings reported by the review tool
regarding the package's repository
and how to resolve these.

Failures and warnings are grouped by their type.
Their messages are used as headings and
`{}` represents a placeholder.

# Table of Contents

<!-- MarkdownTOC depth=2 autolink=true bracket=round indent="  " -->

- [Failures](#failures)
  - [Missing a README file](#missing-a-readme-file)
  - [No semantic version tags found](#no-semantic-version-tags-found)
- [Warnings](#warnings)
  - [Only found pre-release tags.](#only-found-pre-release-tags)

<!-- /MarkdownTOC -->

---

# Failures

## Missing a README file

Every package must have a readme
that informs users of what they can expect from the package.
You should include information on what the package does,
how it can be used and any other information you think is useful.
For color schemes and themes,
screenshots are greatly appreciated.

## No semantic version tags found

Package Control requires you
to push tags to your repository
in order to communicate
what should be offered to users.
These tags **must** follow
the format of [semantic versions][semver].

[semver]: http://semver.org/

It's not that you have to follow
everything that semantic versions ask for,
since they are mostly intended for libraries
dependency control,
but the format itself is used
to determine whether a tag is supposed to be a release
or some other random thing that has been tagged
for a different reason.

Examples for semantic versions
(note that the optional `v` prefix is stripped):

- 0.1.0
- 1.0.0
- v1.2.3
- v2.3.4-beta.1 (*not installable by default; see below*)
- 2017.1.2

Examples that are *not* semantic versions:

- 0.1
- 1.0
- 1.0.0.0

### How to create and push tags

A [tag](http://git-scm.com/book/en/v2/Git-Basics-Tagging)
is a named reference
to a blob (commit)
in your git history.
Creating (and pushing) a semantic version tag
equals to making a release.

You usually make a release 
from your main branch 
when you consider your repository
in a state mature enough 
to be consumed by users.
For an initial release,
the versions `1.0.0` or `0.1.0`
could be appropriate.
We prefix our tags with a `v`
to indicate that these tags
mark a *version* of our package.
Package Control will strip
the optional `v` prefix.
The following commands
will create and push a git tag
from the current HEAD:

```sh
$ git tag v1.0.0
$ git push origin v1.0.0
```


---

# Warnings

## Only found pre-release tags.

Pre-releases are only installable
if you explicitly configure Package Control
to install pre-release versions of a package.
A such,
it is usually not a good idea
to only host pre-release tags on your repo.

For reference,
check the `install_prereleases` setting
on PC's [settings documentation][pc-settings].

[pc-settings]: https://packagecontrol.io/docs/settings
