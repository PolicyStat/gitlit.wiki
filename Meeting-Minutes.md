# Client Meeting Tuesday, Sept. 9, 2014, 1:30pm
### Present: Sydney, Devon, Ian, John, Wes
Agenda:
* Feature Discussion/Clarification
* User stories
* Constraint Discussion
* Other requirements
* Timeline discussion
* Open Questions/Issues
* Any other questions/comments/concerns
* Wrap up & next steps

### Notes taken:

On generalities of the project:
* project will be a wrapper around git, api
* detecting html changes, relating them to a commit
* project should “build a little bit on top of git”
* use data format we come up with to piggy back on git
* html->repo, repo->html is the functionality to implement
* 2 users: (1) html->repo a developer, end user, command line, core functionality, (2) word doc non-technical people, gui, web browser, side-by-side diffs illustrated

On UI requirements:
* split diff view--visual representation of changes
* line-by-line pull request tool
* accept/reject merge conflicts visual tool

Testing recommendations:
* tdd
* discuss tools later after we do some research
* encourage pull requests and some level of review
* have at least one other person review your own code

On documentation: 
* make useful docs available
* look into sphinx

Next meeting: 
* good candidates for dev/tech tools: purely js, node.js, or browserify
* Features discussed, see Features page for details
* Tool should have developer-level command line tools, and basic user-level tools that have UI for those uncomfortable/unfamiliar with command-line tools.

Excerpt from email regarding features:
> Here is my low fidelity brain dump of user stories:
>
>## Core CLI
>
>* Convert HTML to git repo
>* Output HTML from git repo
>* Input new HTML and update git repo as a commit
>
>## Diff Viewing
>
>* Javascript API and rudimentary interface for viewing split diffs of HTML (https://github.com/blog/1885-better->word-highlighting-in-diffs)
>
>## Change Requests (Pull Requests)
>
>* Javascript API and rudimentary interface for creating a Change Request via a new branch from master
>* Javascript API and rudimentary interface for accepting complete PRs and committing them to repo
>* UI for accepting/rejecting pieces of a change request interactively
>* UI for resolving merge conflicts


# Project Manager Meeting Friday, Sept. 12, 2014, 10:00am
### Present: Sydney, Devon, Ian, John, Sriram

### Notes taken:

On language/tools:
* shifting focus to js-only implementation
* VM request successful

On organization:
* Consider splitting off into sub-teams for UI work and backend work
* project will translate nested structure of HTML docs to structure of git repo
* create requirements list with risk and priority for next meeting
* Should there be a separate repository for each document? (This could create issues, ask client about this)
* If users use basic Git commands on the repository, what if they break things? How helpful should our tool be?

Next meeting:
* present feature list with priority and risk assessments