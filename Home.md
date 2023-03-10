Welcome to the raku/doc wiki!

This page shows the roadmap related to Raku documentation, both for volunteers (see _Community_ below) and interested parties.

If you are working on something for Raku documentation, please be sure there's an open ticket on one of the repositories; Please also join the monthly status call (Second Saturday every month at noon Eastern TZ at https://meet.jit.si; room: raku-docs) to discuss ongoing efforts or to get involved!
Upcoming calls on Apr-08 (March call cancelled due to great success of collaboration on irc&github!)

## Repositories

Documentation work for the Raku community is split over several repositories:

* [doc](https://github.com/Raku/doc) - This repo. The docs for the Raku language, including some information about specific compilers **_content authors_**
* [doc-website](https://github.com/Raku/doc-website) - For building and deploying the HTML website for raku/doc. **_web, module developers, content authors_**
* [rakudoc](https://github.com/Raku/rakudoc) - A command line reader for raku documentation - can be used with this repository or installed modules **_module developers_**
* [npm](https://github.com/Raku/npm) - Compiler tooling - documentation exists on architecture and opcodes available for compiler writings **_core developers, documenters_**
* [moarvm](https://github.com/moarvm/moarvm) - primary VM backend for nqp - documentation on VM architecture **_core developers_**
* [Raku Steering Council meeting](https://github.com/Raku/Raku-Steering-Council/blob/main/minutes/20220402.md) - these need to be converted to actionable items or discussions in doc repositories.

We have defined several milestones on various projects (linked above) - doc & doc-website both have milestones schedule by quarter, showing the priority of tickets in the short term. Anything that doesn't have a milestone is part of the backlog, and may need some grooming. If you want to volunteer for a ticket but are unsure how to proceed, please join IRC and ask.

| Milestone | Desc | raku/doc | raku/doc-website | nqp
|--|--|--|--|--|
| * | All doc tickets |  [issues](https://github.com/Raku/doc/issues) | [issues](https://github.com/Raku/doc-website/issues) | [issues](https://github.com/raku/nqp/issues?q=is%3Aissue+is%3Aopen+documentation+label%3ADocumentation)
| 2023-Q1 | due by March | [issues](https://github.com/Raku/doc/milestone/4) | [issues](https://github.com/Raku/doc-website/milestone/3)
| 2023-Q2 | due by June  | [issues](https://github.com/Raku/doc/milestone/5) | [issues](https://github.com/Raku/doc-website/milestone/4)
| backlog | lowest priority | [issues](https://github.com/Raku/doc/milestone/6) |


## Needed

Any authors or editors greatly appreciated. Stop by #raku-doc on IRC to chat; If you can't, an email on perl6-users will eventually find us, or submit a PR to start a conversation, or start a github discussion, etc.

You don't have to understand raku when you start; the community can help you with questions about how things work. Look at "good first issue" tickets in issue trackers (mainly in raku/doc)

## Community

### IRC - raku-doc
* [webchat](https://web.libera.chat/?channel=#raku-doc)
* [logs](https://logs.liz.nl/raku-doc/live.html)

## Ongoing Work
After every Rakudo compiler release, we should
* Create a ticket from the ChangeLog with a checklist for each documentation-worthy change
* Update the required Rakudo version to run the test suite in xt/01-raku-version.t

### Roles
In no particular order: <!-- each of these could use a sentence or two of description -->
* Product Owner
* Front End (web)
* Authors
* Editors
* QA - web
* QA - code
* POD6/Documentation Tooling
* Users ( primarily via the web)
* DevOps
