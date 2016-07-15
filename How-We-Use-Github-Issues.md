GitHub Issues are a common space shared among all members of the Digital Team and a variety of internal stakeholders and external consultants. Issues help us keep track of our work, they provide a forum for dialogue, and they relate valuable information to other people who share an interest in our important and high profile work.

There are myriad ways GitHub issues could be organized (or not), and there is no right strategy for all organizations or projects. In the interest of establishing some order across our many repositories and projects, at StoryCorps we use the schema outlined below to stay on top of issues. The goals of sharing this strategy are:

- to ensure that all members of the team have the level of detail necessary to quickly and efficiently document and organize their work.

- to ensure that all team members and project managers can quickly and efficiently view the status of all issues quickly and without having to ask "what does this mean?"

- to ensure that reports can be compiled quickly and efficiently from GitHub issues without having to edit for grammar, punctuation, list views or other styles.

This document is a living document and is subject to change. Please refer to it before adding to or updating any issues on StoryCorps' GitHub repository. Send any changes or suggestions for the document to dhaddock@storycorps.org.

##Issue Titles vs Issue Content and Comments

**Issue Titles** 

Please ensure that all issues _titles_ are human readable, specific, succinct and non-technical. Titles are the quickest way to skim a long list of issues. Titles are like subject headings on email. Give your GitHub issue a clear title that differentiates it from the others in queue and provides the necessary detail to know what the issue is without being a technical expert on the project. 

Know your audience: GitHub issues are not just for you to keep track of your assignments. Assume that your issue title will be copied and pasted into a report that will be shared with executives, external consultants or all staff.

**Examples of a Good Issue Title**

> Implement new functionality to email the author when creating a new post

> Fix problem where author emails are not sending when new post is created

> 404 error on new user sign up

**Issue Content (and Comments)**

Issue _content_--what GitHub calls the issue _comment_--and all community comments on issues should be clear, direct and easy to parse. Avoid open and indirect questions wherever possible. If a question or questions are necessary in your issue, then clearly distinguish them so that the reader can parse your question and respond to you quickly in a comment. If it is possible to contact your intended team meet on another channel to ask your question, then please do so.

Make use of [markdown](https://daringfireball.net/projects/markdown/basics). Markdown will help you easily generate heading styles, bold, italics, lists and links in your issue to help make it more readable for your audience.

Know your audience: Every developer on your team, every project manager, and every external consultant has a lot on their to-do list. Include the necessary information to get a response quickly, get you unstuck, or get the issue reassigned to another party. Do not assume that your issue content is only for you to read. On the contrary, assume that it will be read by several others, including department or organization leadership, as well as external consultants.

**Example of Good Issue Content / Comments**

> When a user creates a new post, a notification should be automatically sent to the author. 

> To replicate the issue, click Create > New Post.

##Labels

Labels are powerful and can become unusable very quickly without a central organization strategy. Please avoid creating new labels without discussing them with your team mates and getting approval from project leadership first.

Issues should not be used to reference a specific set of features or functionality, a project milestone, or other usages that would not be relevant to the entire population of issues in the repository. As a general rule of thumb, all issues could feasible have the status of "ready to test", but the label "log in problems" or "version 2 improvements" would only be applicable to a finite set of issues.

We use GitHub labels in three explicit ways:

- Project Management
- Issue Status Reporting
- Issue Categorization

StoryCorps' Git Flow is as follows: Assign -> Build -> Test -> Stage -> Release

For each project's repository, the following labels should be used as specified.

- **Project**: This label is for project management only. It may be used to indicate a mega issue associated with a discrete high-level project objective with several subtasks.

- **Bug**: Indicates a bug in the product. Bugs are problems with existing functionality. Bugs are not design flaws, design choices or incomplete features. All issues not labeled "bug" are considered improvements, and it is not necessary to label their type.

- **In Progress**: This status indicates that you are actively working on this issue. A query on GitHub for your username and the "in progress" label should clearly indicate everything you are currently working on.

- **Ready for Testing**: Indicates that all work is complete pending quality assurance testing.

- **Tested and Working**: Indicates that the item has been tested and is working properly.

- **Ready for Release**: Indicates that all work is complete and that all testing is successfully complete.

StoryCorps' Git Flow as translated into the above labels is: In Progress -> Ready for Testing -> Tested and Working -> Ready for Release

By using the above labels, it is not necessary to remove a label when you change an issue's status. Simply add the label indicating the next step in the Git Flow.

All issues must have the label "tested and working" and "ready for release" before being merged into a master branch.

##Milestones

Milestones are used to indicate major and minor version releases. 

For desktop and mobile software that must be released as a complete, discrete application, milestones should follow the version number of the application and be associated with the expected release date. Examples include: "2.3.0", "2.5.0", "3.0", etc.

Since websites and web-based projects can be updated continuously, milestones for these repositories should indicate a major feature or project benchmark and be associated with the expected release date. Examples include: "Reservations system bugs", "Automatic Email Improvements", "Community Functionality", etc.

All in-progress issues should be associated with a milestone.

##Lists

Issues may have many subtasks or components that you, project managers and external consultants will need to keep track of. GitHub markdown makes it possible to easily create lists of checkboxes that will help everyone quickly know how much progress has been made on a given issue. Not only are they interactive (see the example below), but they automatically include a progress bar and status indicator in GitHub's list view for issues, i.e., "3 of 5 issues complete".

Use GitHub lists to break apart an issue into its necessary subtasks or components. In the event a list of subtasks for a given issue need to change while the issue is in progress, just update the issue by editing it and adjust the list as necessary. Lists work well in comments, too, but avoid spreading out a list among the main issue content body and subsequent comments on the issue to keep all list items together visually.

List Syntax

`- [ ] Item 1`

`- [ ] Item 2`

`- [ ] Item 3`

List Example
- [ ] Item 1
- [ ] Item 2
- [ ] Item 3

While GitHub lists will help you keep track of a discrete list of subtasks for a given issue, tasks in these lists are not directly or automatically associated with other GitHub issues. If you wish to associate items in a list with different GitHub issues, for example, you will need to manually include each issue as a link or reference (see below) to that issue and check it off manually when the listed issue is closed.

##References

Just as it may be helpful to create a discrete list of tasks in a given issue's content body, it may also be helpful to associate one or more issues to a another issue. 

The syntax for referencing issues across a repository is simply to add a # and the issue number, i.e., #23, to reference issue number 23 for the given repo in an issue's content body or issue comment.

Any time you are deconstructing an issue into smaller, more bitesized issues, please ensure you reference the parent ticket in the child issue's content body. This will ensure that the child issue and its status is associated with the parent issue.

If your issue includes task lists *and* child issues, please ensure you are manually updating check lists since they are not directly associated with child issues.