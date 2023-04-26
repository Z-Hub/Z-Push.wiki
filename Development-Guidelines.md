_**THIS PAGE IS WORK IN PROGRESS. FEEL FREE TO CONTRIBUTE AND/OR EXTEND IT.**_
# Introduction

~~Since 14.08.2015 Z-Push is hosted and developed on the Z-Hub community stack, available at [www.z-hub.io.](https://www.z-hub.io./) As bugtracking system, JIRA is used, available at [jira.z-hub.io](https://jira.z-hub.io/). A Z-Push wiki is available at [wiki.z-hub.io](https://wiki.z-hub.io/).~~

~~The old SVN was migrated to git and is managed using Stash available at [stash.z-hub.io](https://stash.z-hub.io/).~~

~~The old SVN is available as read-only at: https://svn.z-push.org/.~~

Updated locations as of 17.05.2021. Read more at https://forum.kopano.io/topic/3738/packages-and-services-available-under-new-locations 
# Contributing

Contributions are very welcome!

The basic contribution workflow is:

1. Create a user in JIRA
1. [Get in contact](mailto:contributing@kopano.io) to get permissions to Stash
1. Find or create a ticket for your contribution in JIRA
1. Assign it to yourself
1. Start progress of the issue in JIRA
1. On the right side, there is a link called "Create branch"
1. Select the type, generally "feature" or "bugfix" (see constraints below)
1. Create branch in the z-push repository (please do not create your own repository) - **branch from develop!**
1. Checkout your branch
1. Develop
1. Commit & push upstream (see commit message constraints below)
1. Make a pull request (generally against develop, but might be a different branch for special cases)
1. Update your ticket

## Commit message

Z-Push is licensed under AGPLv3 and so all contributions must be released under the same license. A git hook makes sure that every commit message contains the sentence "Released under the Affero GNU General Public License (AGPL) version 3.".

A valid commit message is:

    ZP-123 Awesome new feature. Released under the Affero GNU General Public License (AGPL) version 3.

* ZP-123

    is a JIRA ticket. This ticket must exist before the commit can be done. If you want to fix an issue, search for the issue in JIRA, assign the ticket to yourself or create a new ticket.

* Awesome new feature. 

    Describe you code with a few words or sentences. The extensive description should be available in the ticket.

* Released under the Affero GNU General Public License (AGPL) version 3. 

    The license sentence needs to be appended to your commit message to be allowed in our system.

If your commit message does not contain these three parts, the commit will be rejected by the system.
# Branch names

Z-Push uses the Gitflow branching model, described [here ](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)and [here](http://nvie.com/posts/a-successful-git-branching-model/).

JIRA & Stash are compatible with this branching model.

When pushing upstream only bugfix, feature or hotfix branches are accepted, like:

    feature/ZP-123-awesome-feature