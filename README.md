---
Description: >-
  Thunderbird is a powerful and customizable open source Email client with
  millions of users. It is based on the Mozilla platform that Firefox is also
  built on. These docs teach you how to contribute!
---

# About Thunderbird

## I Want to Start Hacking

This page has some information on how to get plugged into the Community. If you are ready to start hacking, head over to one of the following sections.

### [Contributing to Thunderbird](thunderbird-development/getting-started.md)

Get all the information you need to set up your development environment and get ready to hack on Thunderbird. Note that all contributors are required to follow the [Community Participation Guidelines (CPG)](https://www.mozilla.org/en-US/about/governance/policies/participation/).

### [Add-on Development](add-ons/about-add-ons.md)

If you'd like to learn to develop add-ons for Thunderbird, check out our add-on documentation with examples, tips and links to relevant resources.

## Report Bugs and Request Features

### [Bugzilla](https://bugzilla.mozilla.org)

Thunderbird uses Mozilla's Bugzilla platform to report and track bugs. The site can also be used to generate enhancement bugs, which can be used for feature requests. If you want to become a contributor to Thunderbird, you will need an account on Bugzilla as you will submit patches through this platform.

### [Profiling Thunderbird Performance](https://support.mozilla.org/kb/profiling-thunderbird-performance)

Creating a performance profile can be useful for developers to find the causes of high CPU load or slowness in Thunderbird.

### [Thunderbird on GitHub](https://github.com/thunderbird)

If you want to contribute to the Thunderbird website, this documentation, or addons.thunderbird.net - you can find those repositories and their issue trackers on the Thunderbird GitHub page. You'll need a GitHub account to contribute there.

## Getting Plugged into the Community

We have a complete listing of the ways in which you can get involved with Thunderbird [on our website](https://thunderbird.net/get-involved). Below are some quick references from that page that you can use if you are looking to contribute to Thunderbird core right away.

### Mailing Lists

If you want to participate in discussions about Thunderbird development, these are the main channels.

1. [**TB-Planning**](https://wiki.mozilla.org/Thunderbird/tb-planning)**:** This mailing list is higher level topics like: the future of Thunderbird, potential features, and changes that you would like to see happen. It is also used to discuss a variety of broader issues around community and governance of the project.
2. [**Topicbox**](https://thunderbird.topicbox.com/groups/developers)**:** A moderated mailing list for discussing engineering plans for Thunderbird. It is a place where you can raise questions and ideas for core Thunderbird development.
3. [**Add-on Developers**](https://thunderbird.topicbox.com/groups/addons): A list for Thunderbird add-on developers and aspiring add-on developers to ask questions and share knowledge.

### Chat

If you want to ask questions in real-time about how to hack on Thunderbird, you can join our development chat channel at [\#maildev:mozilla.org](https://chat.mozilla.org/#/room/#maildev:mozilla.org)

## Site-Level Concerns

The following issues affect the developer.thunderbird.net site itself and require council or deployment-team action:

- **#137** — Support header link should point to developer community, not general support
- **#220** — Color contrast too low on table of contents links
- **#229** — Columns and feedback trigger layout issues
- **#232** — Logo update on developer.thunderbird.net

These are tracked as open issues. Site-level changes are outside the scope of documentation PRs and should be raised with the Thunderbird council or deployment team.

## Deprecated Issues

The following issues reference obsolete workflows or tools no longer relevant to Thunderbird:

- **#23** — hg bookmarks configuration: Thunderbird migrated from Mercurial to Git; this is obsolete
- **#22** — mq page banner recommending bookmarks: Mercurial MQ is obsolete after Git migration

These issues should be closed by the council as stale/obsolete.

## Pending Council Decisions

The following issues require council or maintainer review before action:

- **#198** — Remove section about supported Manifest Keys and supported APIs: The referenced sections (`add-ons/mailextensions/supported-manifest-keys.md` and `add-ons/mailextensions/supported-webextension-api.md`) link to external documentation and may still serve as entry points. Removal requires council approval.
- **#162** — Name suggestion for "K-9 -> Thunderbird For Android" release: This is a historical naming question for a past release, not actionable for documentation.




