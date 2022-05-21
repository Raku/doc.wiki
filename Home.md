Welcome to the raku/doc wiki!

This page is intended to show an overview of current efforts and future plans related to documentation, both for volunteers (see _Community_ below) and interested parties.

If you are working on something for Raku documentation, please be sure it's listed here; Please also ask to join to the monthly status call to discuss ongoing efforts or to get involved!

##  [Blockers](https://github.com/Raku/doc/labels/Blocker)
### html build

The [build of html documentation](https://github.com/Raku/doc/issues/3904) has ~been broken~ mis-documented since at least July 2021; Current issue appears to be the legacy documented build command triggering a bug in Documentable. The build process should be transparently documented so that anyone is able to work on issues that require a built site to test against. The documentation issue is expected to be resolved on May-09.

Blocked tickets include, are not limited to: [#1480](https://github.com/Raku/doc/issues/1480) | [#4072](https://github.com/Raku/doc/issues/4072) | [#4071](https://github.com/Raku/doc/issues/4071) | [#4067](https://github.com/Raku/doc/issues/4067) | [label:build](https://github.com/Raku/doc/issues?q=is%3Aissue+is%3Aopen+label%3Abuild+) | [label:site](https://github.com/Raku/doc/issues?q=is%3Aissue+is%3Aopen+label%3Asite+)

## Projects

Many items raised in this [RSC meeting](https://github.com/Raku/Raku-Steering-Council/blob/main/minutes/20220402.md)

The [issues list](https://github.com/Raku/doc/issues/) and this wiki itself contain many requests, wishlist items, potential improvements,
and bugs. Need to map these out into specific action plans, some of which can be resolved by PRs already in progress,
some which will require discussion, and some which require a simple matter of programming to resolve.

### Dynamic site
There has been a long standing request to consider migrating the site to a dynamically generated one instead of a statically generated one. There is an effort started some time ago that is available for testing. [temporarily hosted sample](http://164.90.207.89:10010/); [source](https://github.com/Altai-man/docs.raku.org).  This site includes *many* changes, however, not just static to dynamic: new styles, runnable code snippets, updated search, JS, and may be considered a potential solution to several logged issues.

<!--
Finanalyst: notes that one issue is the primary content vs. the secondary content; (editors then cannot easily edit those secondary files - they are missed) ; also npm/node - purely for highlighting, can build 
-->
## Community

### IRC
Added a new channel, #raku-doc

### Meeting
There are a limited number of folks working on Raku/doc and related issues, and it's important that we
communicate as a team. Starting in May of 2022, there will be some sort of (probably) monthly "call". Reach out to
`[Coke]` or on `#raku-doc` on IRC (see https://raku.org/community/irc) if you want to join (it will be a private meeting but easy to get an invite)

First call will be at https://meet.jit.si/raku-docs-2022-05

If you're reading this and on IRC, please join the newly created #raku-doc on IRC.

Interested attendees: [@coke](https://github.com/coke), [@Altai-man](https://github.com/Altai-man), [@codesections](https://GitHub.com/codesections), [@dontlaugh](https://github.com/dontlaugh)

### Squashathons
Squashathons - we used to be able to get folks together regularly to hack on raku/rakudo/doc issues, but this seems to have stopped. We should probably remove references to this from our meta docs: [#4066](https://github.com/Raku/doc/issues/4066)

## (Actual) [Documentation](https://github.com/Raku/doc/labels/docs)
Any tickets tagged "Docs" should be for updates or new documentation. We should consider a separate tag for tickets that impact the documentation but are not about a particular feature, e.g. [marking which version a feature is part of](https://github.com/Raku/doc/issues/302), and yet again about editorial concerns about styleguide changes, etc.

Recommendation of ordering:
* Existing submitted documentation PRs, e.g. [#4047](https://github.com/Raku/doc/pull/4047)
* Anything simple so we can close the ticket
* Checklists for release information in reverse order (newest first)
* Oldest tickets first

Documentation in related projects: Should also consider efforts around:
* nqp opcode documentation
* moarvm architectural documentation

## [Site](https://github.com/Raku/doc/labels/site)
There are several issues related to the docs.raku.org site; These include some major project items (above), but also potential changes to styles, presentation, bugs in certain browsers, etc.

## Ongoing Work
After every Rakudo compiler release, we should
* Create a ticket from the ChangeLog with a checklist for each documentation-worthy change
* Update the required Rakudo version to run the test suite in xt/01-raku-version.t
* Cut a documentation release? [#2690](https://github.com/Raku/doc/issues/2690)
