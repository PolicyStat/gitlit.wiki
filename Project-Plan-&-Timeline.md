Here be the Project Plan and a timeline of goals for the project to be completed.

# Mini-Sprint 0: 9/18/14 - 9/22/14

* Migrate the information from the wiki (the Problem Statement and proposed feature list are particularly valuable) to Sphinx (or whatever documentation tool you decide on) so that it can be committed to source control. 
* Verify Installation of tools & libraries via tutorial tasks (and similar "hello world"-esque tests)
    * node.js
    * Browserify
    * js-git

# Sprint 1: 9/22/14-9/26/14
* Mock up UI for committing new version of document
* Create CLI which prints out library versions 
    * Support a -v command that prints out the version of js-git and exits, along with a unit test on this
    * Support a status command that prints whether or not a git repository exists in your current working directory, along with at least one unit test on this
* Create README.md with info on how to set up development environment for new contributors
* Investigate ways to keep track of repository metadata
    * Generation order
    * Tag information
    * Attribute information

# Sprint 2: 9/26/14-10/3/14
* Further UI mockups
    * Repository Initialization UI
    * Look at CSS frameworks and things to make UI look decent
* Start on repository initialization
    * Given an HTML document, parse it into a directory that will be tracked by js-git
* Finalize repository structure & metadata tracking
    * Metadata file structure
    * ID-generation method

# Mini-Sprint 3: 10/3/14-10/10/14
Since Rose Students have fall-break during this week, it is short for students, thus, this sprint is going to be smaller since not all the developers will be available to work.

* Finish off any backlog tasks
* Supplement unit tests
* Begin file-generation from repository
    * Read file directory into memory for HTML file generation

# Sprint 4: 10/10/14-10/17/14
* Continue file generation work
    * Writing HTML from repo directory
    * Generate after initialization with POR-id's
* Add commit functionality
    * Look into doing diffs between revisions
    * Write new revision to Git repo

# Sprint 5: 10/17/14-10/24/14
* Refine UI tools
* Create branches of sections & subsections

# Sprint 6: 10/24/14-10/31/14
* Pull requests (Command line)
* UI for Diffs

# Sprint 7: 10/31/14-11/7/14
* UI refinement for Diffs
* Begin on UI for Pull requests

# Sprint 8: 11/7/14-11/14/14
* Acceptance testing
* Add parser for XML