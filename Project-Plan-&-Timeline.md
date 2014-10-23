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
* Refactor HTML-to-Repo code to be more unit testable
* Begin file-generation from repository
    * Read file directory into memory for HTML file generation

# Sprint 4: 10/10/14-10/17/14
* Continue file generation work
    * Writing HTML from repo directory
    * Generate after initialization with POR-id's
* Create UI workflows to show example scenarios of how users would interact with the tool

# Sprint 5: 10/17/14-10/24/14
* Refine UI workflows
* Refactor Repo-to-HTML code to be more unit testable
* Supplement unit tests
    * Add any missing unit tests for HTML-to-repo
    * Add unit tests for Repo-to-HTML
* Investigate ways to keep track of text node ordering
    * XML-style text-tail tracking
    * Adding custom tags around text nodes with id information


# Sprint 6: 10/24/14-10/31/14
* Decide on way to keep track of text nodes
* Finalize repo-to-HTML generation
* Continue supplementing unit tests
    * Add any missing unit tests for pre-existing features
    * Begin adding commit unit tests
* Basic commit functionality
    * Adding commit to js-git repo
    * Updating files in repo to represent the most up-to-date file

# Sprint 7: 10/31/14-11/7/14
* Finalize commit functionality
* Unit tests
    * Add any missing unit tests for pre-existing features
    * Begin adding diff unit tests
* Begin diff feature work
    * Set up CLI command for diff with args
    * Investigate shelling out to git & grabbing output vs. completely custom diffing

# Sprint 8: 11/7/14-11/14/14
* Finalize decision for diffing: custom diffing vs. git diffing
    * If custom diffing, enumerate "features" and functionality that needs to exist in diffing
* Unit tests
* Continue diff feature work
    * Based on decision, begin implementation
        * Work on first set of "features" for custom diffing
    * Add diffing to commit command (when commit, at least display a diff) 

# End of Fall Quarter for Rose Students