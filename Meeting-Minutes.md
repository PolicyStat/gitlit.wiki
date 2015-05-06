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

# Client Meeting Tuesday, Sept. 16, 2014, 1:30pm
### Present: Sydney, Devon, Ian, John, Wes
Agenda:
* Tools investigation
    * What did we find
    * What are we planning on using
    * WHY do we plan on using that?
* Timeline
    * Look at timeline, check for reasonable-ness
    * Edit as necessary
    * Add anything that’s missing
* Open Questions & Discussion
* Next Steps
    * System Design & Architecture
    * Setting up Dev tools
* Outstanding issues/concerns/comments

On Tools:
* js-git runs on top of node.js
* Can js-git run on a browser? - High priority
    * Update: js-git can run on a browser, might need to investigate what this means & how we want it to interact with Server-side code.
* Documentation generators - sphinx (recommended), jsdoc
    * Update: Sphinx works with Javascript, just takes a bit more configuration

On Timeline:
* Prioritization is most important part
    * Wes: Looks good, dates may be wrong, but priority seems right
* Acceptance testing at the end of every sprint

On Open Questions:
* Don't think too much on usage
* Use cases - "is this html? if not throw warning, else ignore"
* Create cases where the repository becomes corrupted, and handled cleanly

* Touch html nodes, translate into html
* Things that aren't renderable (json, xml) - put it in html, let user look at it through browser
* set a flag in the repository: "File_format = html"
* git log command isn't as important to implement

* How to deal with remotes through interface: 
  - Ability to set repository as public/private
  - Remotes are out of our scope with documents
* Include repository "fixtures" in test data for reliable tests. 
  - Git repository within our git repository
  - Test data that creates a temporary repository
* Repository of documents (if possible)
  - low priority
  - Future-proof: Make document indexable to other documents
* How users interact: simplest UI possible
* Use Cases:
  - Full replacement - "Here's the new thing, figure out what I did"
  - Version branches
* Branches that are only based on a subsection - "cool idea"

  Design Related:
* Style-based diffing - very difficult
* Side-by-side diff, not inline.
* Limit the list of attributes that you care about changing.
* Decide what html elements on which attributes we care about
* Outsource rendering to the browser

Next Steps:
* Set up the environment

# Project Manager Meeting Friday, Sept. 19, 2014, 10:00am
### Present: Sydney, Devon, Ian, John, Sriram

### Notes taken:

* Project goals
    * The project has changed a bit from being in-depth git tool for developers and HTML editing, and more like git for-dummies.

* Discussed architecture and how we see the application working
    * Came up with an interaction diagram that shows the end-to-end interaction of all the pieces of the system

* Authentication
    * This will likely be important, as users will need to guarantee that only valid users edit the documents
    * Even if we leave that as something for others to implement as part of their organization, we should do a proof-of-concept

* Sections
    * If we're abandoning Section-based branches and such, then do we need a file system to handle these?

* Data flow
    * How does Wes envision the data flow?

Next meeting:
* Show work completed this sprint

# Client Meeting Tuesday, Sept. 23, 2014, 1:30pm
### Present: Sydney, Devon, Ian, John, Wes
Agenda:
* Library options
  * Discuss what we found about js-git and why it may not work in more detail if desired
  * Options if js-git won’t work for us
  * Risks & Challenges for options moving forward
* Data flow diagrams
  * Look at them together 
  * Build consensus on what the right flow of data should be
  * Evaluate whether js-git will serve the functions we need for the data flows
* Current status
  * Where we are
  * Outlook for this sprint and next
* Questions/Comments/Concerns

Notes:
* Best possible route: Work with js-git. If we run into something js-git doesn't support, shell out to git.
* If we hit a roadblock with the web client, proceed on the CLI, and make http calls and shell out.
* Ignore remotes, push, fetch.
* "Pull request" should actually be a merge request.

Data Storage:
* Every node can have a child (<span>)
  - Every node is a folder.
* Ordering of files: Name-based or data-based
* .txt files for the context, folders for everything else, json for metadata.

Timeline:
* example command line functions: PSO commit, PSO add
* Google "Node.js command line application"


# Project Manager Meeting Friday, Sept. 26, 2014, 10:00am
### Present: Sydney, Devon, Ian, John, Sriram

### Notes taken:
* Reviewed data flows 

** Add to upcoming sprint to update problem statement and other wiki pages to reflect lack of remotes **
** Perhaps make another page of out-of-scope features that used to be a thing **

* Reviewed meeting with Wes and what we discussed, specifically the js-git discussion

* Reviewed individual responsibilities for this sprint and our progress
    * Ian
        * UI Mock-up: Decent first go, do iterate on it, maybe some sort of wireframe, or paper copy, then get everyone else to comment on it on GitHub.
    * Devon
        * CLI: Looks good, keep working on it
    * John
        * CLI: Where is it? Showed Sriram what he had
        * Git Metadata: No real progress yet.
    * Sydney
        * Docker: Done, but needs to be iterated upon, also use branches in the future

* Talked about the file structure decision

# Client Meeting Tuesday, Sept. 30, 2014, 1:30pm
### Present: Sydney, Devon, Ian, John, Wes
Agenda:

1. Status Report
  a.	How things are going
  b.	Projected problems/issues, if any
2. GUID discussion
  a.	Forcing GUIDs to guarantee section matching
  b.	Options if we don’t force GUIDS
3. Timeline Goals
  a.	Our Timeline is currently decent for priority of what to work on order wise, but not time wise. So we should get some date deadlines firmed up
4. Table-based vs. Name-based construction order
  a.	We’ve had some discussion on the GitHub docs, but let’s talk about it in-person as well
  b.	This could take a while, so we will want to do this last
5. Closing comments/concerns

Notes:
* Wes suggests Lexicographic ordering, but is in the same boat of experience as we are about it.
* We need to move ahead with our project.

On GUID Discussion:
* Wes is ok with our idea of forcing IDs to each tag. We should use a data attribute to keep the most flexibility. 
* Data -POR -GUID = bigHash

On Timeline:
* Suggests prioritizing most important tasks each week.
* Setting deadlines. Set time commitments for each task.

On Construction Order:
* It would be simpler to do construction order on the front-end with lexicographic than the back-end.

# Project Manager Meeting Friday, Oct. 3, 2014, 10:00am
### Present: Sydney, Devon, Ian, John, Sriram

### Notes taken:
* Talked about current progress
    * Since fall break is next week, we have a short week, thus, should we have a mini-sprint, or a slightly larger sprint that takes 2 weeks?
    * Elected to have a mini-sprint to finish off any tasks on the backlog (i.e. metadata stuff) and then plan out the full sprint that follows up.

* Sriram is going to check in with Wes and see how he feels about the project

# Client Meeting Tuesday, Oct. 7th, 2014, 1:30pm
### Present: Sydney, Devon, Ian, John, Wes, Kyle
Agenda:

• Current Status
    o What got done
    o What didn't get done & why
• Next Steps
• Response from Tim Caswell regarding js-git capabilities
    o How to move forward with affected features
• Open questions/comments/concerns

Notes:
* Kyle will be taking Wes's place for the next 3 weeks.
* Wes would like to see some examples in the docs turned into unit tests
* Should split up functions to make writing unit tests easier:
  - A function that generates what we want to write
  - A separate function that creates the file representation
  - A function that writes to the file
* Not worried about js-git's lack of merge/diff yet, since we'll have to do our own custom diff anyways
* Unit testing should be our priority right now, make sure we can turn any HTML document into our file structure and back.
* Ignore insignificant whitespace, do not ignore significant whitespace
* Estimating 8 hours per week per person of work
* Come up with some system for recording hours, put hours in weekly meeting minutes.

# Client Meeting Tuesday, Oct. 14th, 2014, 1:30pm
### Present: Sydney, Devon, Ian, John, Kyle

Notes:
* Kyle's email: kyle.gibson@policystat.com
* Issues with keeping track of text nodes. Possible solutions:
  - Attribute that keeps track of its own tag and children's tags.
  - Wrap html in our own tags that give them an ID
  - Check out Python's C Elementary(?), LXML parser
* Unit Tests should be smaller, have some test cases that are snippets
  - Use fewer assertions in each test
* Prioritize unit tests UNLESS the feature can be finished very quickly

# Project Manager Meeting Friday, Oct. 17, 2014, 10:00am
### Present: Sydney, Devon, Ian, John, Sriram
* Make sure that comments work
* Also be sure to check bold tags, italics, etc.
* Cases around tags that end later in a document are important 
    * See below
* Sriram thinks that the por-id tag insertion is a good (maybe the best way to handle it)
* Regarding parse5 issue, maybe look into xml parsers?
    * Definitely talk to Wes & Kyle about this
    * Maybe check for missing openings/closings beforehand, since that is likely easier
* Update sprint plan page to be up-to-date
    * Also plan up to the end of the quarter

``` html
<span>hello <bold>goodbye <div> this is neat </div> 
this is the end of the span </span> still bold </bold>
```

# Client Meeting Tuesday, Oct. 21th, 2014, 1:30pm
### Present: Sydney, Devon, Ian, John, Kyle

Agenda:
1. Current Status
   a. What got done last week
   b. What didn’t get done last week
   c. What are we doing this week (or at least, what’s planned so far)
   d. Hours report for last sprint that ended last friday
2. UI Workflows
   a. They have been updated
   b. Feedback from anyone?
3. Next Feature after generation is completely finished
   a. Discuss what the next “big feature” should be
4. Finalize timeline for the rest of this quarter
   a. What do we want to have done by the end of the quarter
   b. What do we think we can have done
5. ID tag discussion
   a. Continue discussion from last week with thoughts from Sriram
6. Comments, concerns, questions


Notes:

* On HTML Validation:
  - If the user puts in faulty HTML we should simply throw an exception, letting them know that their tags are incorrect.

* Plan for the rest of the quarter is to complete commit functionality and make significant progress on diff.
* Giving ID's to text nodes would make keeping track of text documents easier but will cause problems for users.
* Diff could have some sort of statistic showing what percentage of the document has changed.
* We shouldn't use text-and-tail method until we know it works.
* Maybe include test cases that reflect how text-and-tail method would work.

# Project Manager Meeting Friday, Oct. 24, 2014, 10:00am
### Present: Sydney, Devon, Ian, John, Sriram
* Discussed findings of XML-tag-tail & custom tags
    * Sriram thinks: "Thinking of it from an edited standpoint, just showing changes as basic as possible would be usable and certainly give reasonable visibility of the change." 
    * Ian: Google wrote an awesome javascript text comparison API and that would *awesome* to use for our own diffs, as it tells you lots about the text differences & is way more granular that we would need.
* What are we doing next week
    * Going to get started on commits
    * More UI workflow work
* Talked about what our plan for the rest of the quarter
* Near the end of the quarter going to meet with Steve to help transition to him in the Winter.

# Client Meeting Tuesday, Oct. 28th, 2014, 1:30pm
### Present: Sydney, Devon, Ian, John, Kyle

Agenda:
1. Current status
2. XML-text-tail vs custom tags discussion
   a. Results of going through cases
   b. Relation to future features
   i. Diffs & how we are going to do them
   c. Decide on what we should do
3. Js-git & saving repos to disk: Concerns
4. Closing comments/concerns/questions

Notes:
* We voiced our concerns about saving to disk with Js-git. Agreed to move forward until we know more about the issue.
* Kyle suggests letting git do most of the work while we interpret what it gives us.
* Reduce the amount of work that the user has to do to as little as possible.
* Need Wes' opinion on the importance of moves.

# Project Manager Meeting Friday, Oct. 31, 2014, 10:00am
### Present: Sydney, Devon, Ian, John, Sriram

* Status report on commits
* Discussed decisions about diffs, text-tail, and custom tags
* Sriram wants to come up with concrete tasks for commits and diffs for the rest of the quarter
    * Assign tasks to each person to have done by the end of the quarter.
* Add cards for shelling out

* Look into Javascript Drag & Drop for files as opposed to file selection form
* Email Sriram about what happens at the meeting
* Doing tree comparisons would likely be better since no Git dependency

# Client Meeting Tuesday, Nov. 4th, 2014, 1:30pm
### Present: Sydney, Devon, Ian, John, Kyle, Wes

Agenda:
1. Current Status
2. Js-git & shelling out to Git
   a. Current status
   b. Issues with js-git & saving repository objects
3. Diff discussion (this is pretty hefty so I suspect this will be most of the meeting)
   a. Git interpreting vs. Custom diffing
      i. Git interpreting
      ii. Custom diffing
   b. Move detection
      i. Do we care about detecting moves vs. inserts & deletes
      ii. How intelligent do we want to be about it?
      iii. If we do care, XML text-tail OR custom tags?
   c. Sriram’s opinion
4. Comments/Concerns/Questions

Notes:
- Add a ReadMe with description of features and a changelog of pull requests/feature updates
- Look at Travis-CI, Terrerium.
- Before we start Diffs we need to make sure that HTML-to-repo and back to HTML is sound enough to continue building off of it.

On pre-tags:
- Include pre-tags when converting to repo/html
- Look into pretty-printers for this

On Moves:
- Custom tree-diffing algorithm is out of our scope and we should avoid this.
- We care enough about move detection and having tagging to let git do its heuristic text comparison for us.

On js-git:
- js-git does not have the functionality we need for manipulating commits.
  * Commit does not write to anything
- We'd need a serializer to save js-git repository to disk.
- We either shell out to git or start making additions to js-git.
- Possible new task: write an api to save the repo to disk.

# Project Manager Meeting Friday, Nov. 7, 2014, 10:00am
### Present: Sydney, Devon, Ian, John, Sriram

* Discussed current state of project
* Discussed meeting with Wes & Kyle

* We should try to get commits and the finalization of the structure by Monday so that Wes can review us on it
* Doing moves could be nearly impossible in computational complexity if we do it heuristics based comparison
    * Better to just do deletes and inserts, and then figure out whether we want moves
* Be sure to update trello

# Client Meeting Tuesday, Nov. 11th, 2014, 1:30pm
### Present: Sydney, Devon, Ian, John, Kyle, Wes

Agenda:
1. Current Status
2. Diff discussion (this is pretty hefty so I suspect this will be most of the meeting)
   a. Git interpreting vs. Custom diffing
      i. Git interpreting
      ii. Custom diffing
   b. Move detection
      i. Reminder: just going to start with insert/delete, if we can, do moves later
   c. Sriram’s opinion
3. Comments/Concerns/Questions

Notes:
- things not covered by test cases: commits, comments, missing files, special tags (break tags), compare input file to output file in integration tests
- Rewrite ReadMe to be user friendly for people unfamiliar with our software.
- Writing our own diff algorithm would not be difficult if we just look for inserts/deletes. The difficulty comes with determining the type of the change, whether a change is just an edit or a bigger change. 
- Patch generation algorithm is where the challenge is.
- Look into chaining smaller commits.  i.e. if two similar text nodes were swapped, do a commit for moving one node, and another commit for moving the other.
- Determining the difference between insert/delete and edit, or move and change would be the hardest part.

# Project Manager Meeting Friday, Nov. 14, 2014, 10:00am
### Present: Sydney, Devon, Ian, John, Sriram

* Discussed Meeting with Wes & Kyle
    * They feel doing diffing through tree comparisons is *possible*, but has a lot to do, so difficult
* Comment tests
    * Ready to do this, not quite done yet
* Added table for what test cases are covered for visibility
* Be sure to email Wes & Kyle to make sure that they know we aren't going to meet the next two weeks
    * Make meeting times with Steve & Wes for next quarter
* Might want to walk down directory & do diff on each file, making a diff tree
* Parting is such sweet sorrow

# Client Meeting Tuesday, Dec. 2nd, 2014, 3:30pm
### Present: Sydney, Devon, Kyle, Wes

Agenda:
- Review of current status
    - Where are we
    - Next goals
    - New things about this quarter
        - Sprints should be nicer to track since both meetings are on the same day
- John no longer on team
    - What does this change?
        - Discuss workload & project goals, see if they need to be revised with new team size
    - Might be able to get another person
        - Jordon Phillips is another student who is looking to join a team for Senior Project, so we might be able to get him on
        - Doing this might slow down development a bit at first to get him up-to-speed (or at least, he might not contribute a bunch at the start)
- Ready to move on to diffs?
    - Are we satisfied with our testing & where we are at with what we have done?
- Goals for this sprint
    - Test cases missed (or possibly in-flight)
        - Comment tests
        - Self-closing tags
    - Test cases for diffs
    - Calling git diff & getting the output
    - Starting on parsing
        - Probably basics like identifying the type of change (add/delete) & location
- Questions/Comments/Concerns


Notes:
- John is no longer on team
    - Devon: Not critical, but would be nice
    - Wes: If they are compentent, if worth the overhead, then sure, leaving it to us. GREAT VERIFICATION, "outside eyes"
    - difference in productivity should be very small
- Good on just coming up with automated tests, we should try to just use the project on real documents
    - If we find broken behavior, then write tests for that
- For this sprint:
    - Set up as actual project
    - add missing test cases (comments, etc.)
    - use as actual tool try to break
    - Commit test cases
    - great for warm-up sprint

- Little diff work
    - Other stuff is plenty of work
    - Probably difficult to get to
    - So just save until we are totally good with other stuff

# Project Manager Meeting Friday, Dec. 2, 2014, 4:20PM
### Present: Sydney, Devon, Steve

* Jordon is able to join if he wants, but that is up to him and whether other teams need
* We need to do some warm-up work and some testing-type work for this sprint to get some things ready for diffs
* Sprints are going to start and end on Tuesdays
* Going to do real-life tests on their documents to find any issues
* Personal journals & goals for this quarter
    * in email he sent & paper
* Goal is to make the product "complete" by the end of this quarter, maintenance and stuff for next quarter, some new features fall into this.
* There may be some time where we need to video us working on the project
    * This would likely be in the library, need to see how that works out
    * Shouldn't change our process, if they don't like it, too bad
* Steve wants the journals and hours chart on each Tuesday
* Steve's GitHub username is: schenoweth (might be it).
* Steve's Rose email works for ID on Trello, try that out

# Project Manager Meeting Friday, Dec. 9, 2014, 4:20PM
### Present: Sydney, Devon, Ian, Steve

* Talked about meeting & what we did this week
    * Talked about features this week
    * Ran our project on HTML documents and found bugs
        * Quotes
        * &lt; and other ampersand stuff
    * Packaged our project for NPM and stuff
* What Wes wants next
    * Fix any remaining issues
    * Start on diffs
        * Start on diffs with the goal of aiming at the end-goal of Pull-requests and Merging
* Videoing our meetings
    * This week or next week
    * Need to schedule the room for us to meet there 

# Project Manager Meeting Friday, Dec. 16, 2014, 4:20PM
### Present: Sydney, Devon, Ian, Steve

* Talked about meeting & what we did this week
    * Talked about features this week
    * Went over Trello Cards and Repo for Steve's visibility into what we're doing and have done, etc.
* Talked about being blocked by Git Diff
    * Going to poke around the git diff to see if we can get it to work
    * Have our own algorithm in the worst case.
* Talked about what we each did this sprint
* Going to do our video-ing this Thursday
* Merry Arbor Day and a New Year

# Client Meeting Tuesday, Jan. 6th, 2015, 3:30pm
### Present: Sydney, Devon, Kyle, Wes

Agenda:
 - Review current status (fixed executable, got output of git diff)
 - Trouble with parse5 stuff
 - Next steps:
   - begin diff algorithm 
   - improve diff tests
   - work on getting parse5 things working correctly
 - Diff algorithm:
   - look at each "granule"
   - find the "match" of the granule (node, text, tagged, etc.)
   - determine and classify changes that are observed

Discussion:
 - possible solutions to parser/serializer problem
   - Wes' suggestion: partially deserialize nodes as needed from parse5 object to obtain html text
   - other (more laborious) idea: keep both parse5 object and our object and use both to maintain encoded entities
 - next steps
   - turn output to objects to detect differences
   - improving diff testing to give examples of exactly how it should work
 - comments/concerns
   - only tracking body changes 
     - possibly a simpler route
     - may fit better with users' needs
     - ultimately, including head is a trivial amount of extra work
   - how to go about doing the diffing
     - can get git output, but still needs to be interpreted
     - first, get granules. second, see what changed and match where it exists.
     - minimize differences to avoid looking at changes that don't matter
     - if it's only a rename do nothing (it gets renamed every time)
     - note changes and report them
     - Kyle's suggestion: go back and work on minimization after diffs are user facing
- Concerns
  - get heading toward usable, good UI asap


# Project Manager Meeting Friday, Dec. 16, 2014, 4:20PM
### Present: Sydney, Devon, Ian, Steve

* Talked about where our journals were and stuff
* Talked about current status of the project
    * Direction for where we're going next
    * Get the most basic diffs, and get the ability to merge changes in that are usable by a user
* Steve thinks that we should have some regression tests that will show that we are making strictly forward progress with diffs
* Talked about whether we think we'll get to the final state Wes wants by the end of the quarter
    * Final state being the ability to view and select differences in a mergetool for the rendered HTML

# Client Meeting Tuesday, Jan. 13th, 2015, 3:30pm
### Present: Sydney, Devon, Kyle, Wes

* Diffing progress 
    * Last sprint, more time was spent looking at diff output to make sense of how it can be useful.
    * For each diff ran, git will report diff for each file. Parsing individual diffs allows the body to be split into old version and new version of the file. Allows for sentence-level granularity with new lines inserted after punctuation.
    * For metadata files changed, the diffing will have to be done somewhat by hand.
* Displaying output
     * Think of format soon, organizing the data will not be trivial
     * Mock up a concrete representation -- give precise output from the diff

# Project Manager Meeting Tuesday, January 13th, 4:20PM
### Present: Sydney, Devon, Ian, Steve

* Conceptual week
    * Ian and Devon spent lots of time thinking about how the diff info can be used to for a mergetool type usage
* Sydney wrote more test cases, but they need to be resolved with what the output of the diff functionality would be
* Explained the way the diff info would be usable for the mergetool
    * Use the diff to generate old and new versions of the file, and show it to the user to cherry-pick
* For Week 10 demo-thing
    * Wes and Kyle are happy with CLI-level stuff and making it actually work
    * Might be worthwhile to think if we want to invest time into a GUI to make it look nice.
* Showed demo to Steve of what we have so far

# Client Meeting Tuesday, Jan. 20th, 2015, 3:30pm
### Present: Sydney, Devon, Ian, Kyle, Wes

* Diffing progress
     * Basic diffing is finished
     * returns list of objects for diff info (content, type, parent, children)
     * need to examine metadata files for "real" edits (not just name changes)
     * default diff threshold 50% (-M) 
     
* Side-by-side display
     * for rendering html: abandon header, extract from bodies and display in page on L and R
     * tested period and inserted new line

* Concerns
     * algorithms used by diff (similarity index)
     * Patience - not strict enough, other algo even less detailed
     * for text use something more intelligent than plain character comparison
     * proposed threshold: 60%
     * just worry about body for diff selection and display
     * default to pick new head edits
     * try to support multiple versions of git and document which are supported

* Next steps
     * add more test cases for insert/delete
     * rename cases
         * lower priority
     * looking into using diff output to display to user (highest priority)
          * save to disk JSON of user's decisions
          * use that to communicate btw browser and CLI
     * logic associated with split diff (highest priority)
 
# Project Manager Meeting Tuesday, January 20th, 4:20PM
### Present: Sydney, Devon, Ian, Steve

* What's left to do?
    *Have basic diffing working
    *Just need to get diff into a viewable state, and make it usable
* What does Wes want between now and 10th week?
    *Identifying important changes
    *Might be hilariously difficult
* Getting a user experience ready for 10th week demo
* Discussed what we're doing this next week

# Client Meeting Tuesday, Jan. 27th, 2015, 3:30pm
### Present: Sydney, Devon, Ian, Kyle, Wes

* Status report
    * diff testing (moves, need to add test for small edit)
    * new and old versions lining up prepped for
    * basic rendering of old and new versions

* Concerns
    * trouble with using tables - lists specifically, and representing tables themselves
    * merits of resizing vs table structure
    * don't care about attributes/css at all -- assume there are none or perhaps add a background color to signify a change occurred
    * Kyle's idea: render lists ahead of time then split them up
    * proposal: illustrate differences between raw html instead

# Project Manager Meeting Tuesday, January 27th, 4:20PM
### Present: Sydney, Devon, Ian, Steve

* Ian's 10/10 product pitch
* Discussed what Wes wants regarding diffs & displaying them 

# Client Meeting Tuesday, Feb. 3rd, 2015, 3:30pm
### Present: Sydney, Devon, Ian, Kyle

* What got done:
    * Displays diffs!
        * Caveat: bug with unwrapped text nodes next to tags
        * Solution to be implemented: toss text nodes in spans
    * Content additions and deletions

* Next steps
    * Tackle lists ASAP (divs will not break lists inside li tags)
    * Then highlighting
    * Display in browser: have them open our html page (includes js file) in their browser. Use js to dump needed info in there by saving as global variables. Other option: script type 'text/json' and be able to reference that way, always another {document in features area}
    * Add tags around text nodes
    * Add javascript buttons (or maybe just nice radios) for picking changes (force 100% accept/reject for all diff granules)
    * Testing for rendering on
        * converting JSON back and forth
        * mainly test boundaries of the JSON in/out
        * phantom.js or selenium (look at options)
    * Add functionality to save diff choices like a new commit

* Concerns
    * Report more than just content changes, i.e. tag changes
    * Offer info in an optional way ex. mouse over 

# Project Manager Meeting Tuesday, February 3rd, 4:20PM
### Present: Sydney, Devon, Ian, Steve

* Discussed the tag-level and attribute-level changes with regards to future.
* Discussed problem and solution with lining up text nodes.
* Talked about getting the diff and "merge" features finished
* Need to make slide for poster by Monday of 10th week (2/16)
* Need to email Lynn to make sure project description and such is up-to-date
* Likely need to go back and document everything until it is in the grave

# Client Meeting Tuesday, Feb. 10th, 2015, 3:30pm
### Present: Sydney, Devon, Ian, Wes, Kyle

* What got done:
    * Lining stuff up is better (resolved 'absolute' attribute problem)
    * Radio buttons by each insertion/deletion
    * Testing investigation

* What didn't get done
    * Transmitting JSON data from page -- for seeing what's been selected for merge
    * Testing

# Project Manager Meeting Tuesday, Feb. 10th, 2015, 3:57pm
### Present: Sydney, Devon, Ian, Steve

* Emailed Lynn with project profile corrections
* Almost done with merge

# Client Meeting Tuesday, Feb. 17th, 2015, 3:30pm
### Present: Sydney, Devon, Ian, Kyle

* Worked on GUI part of diff feature -- effectively done
    * issues with chrome -- calculates height before css has loaded
    * works in IE and Firefox
    * try using JQuery '.height'
* Merging output still needs to be done
* Need to add business logic
* Send slide to Kyle+Wes

# Project Manager Meeting Tuesday, Feb. 10th, 2015, 3:57pm
### Present: Sydney, Devon, Ian, Steve

* "try to look nice tomorrow"
* write a reflective summary of the quarter
* show up a little early

# Client Meeting Tuesday, Mar. 11th, 2015, 2:50pm
### Present: Sydney, Devon, Ian, Wes

* New ideas for things for a new quarter
    * Maintenance -- adding little things here and there, making the project self-sustainable 
    * add support for modifications
    * note tag changes
    * clean up and refactoring for better design
    * modularize system for additional file type plugins -- Wes is doubtful of usefulness
    * documentation and tutorial

* This sprint:
    * diff features -- use different highlighting (green insert, red delete, yellow mod, violet move)
    * start on documentation

# Client Meeting Tuesday, Mar. 18th, 2015, 2:50pm
### Present: Sydney, Devon, Ian, Kyle, Wes

* Things that got done and didn't get done:
    * changed POR to gitlit in documentation
    * merge fixes -- move, edit identification
        * move logic partially done, other things taking longer than anticipated
        * git renames -- the same w/ different name or 'move-and-edit', will call it an add and delete instead because file names are always changed
        * move the discussion of this problem to text-based, to allow time for thought and reflection

* This sprint:
    * project documentation -- convert README to web page (look that up)
    * merge edit identification
    * add test cases for different merge features

# Advisor Meeting Tuesday, Mar. 11th, 2015, 3:19pm
### Present: Sydney, Devon, Ian, Steve

* Discuss happy charts
* Work to do on documentation

# Client Meeting Tuesday, Mar. 25th, 2015, 2:50pm
### Present: Sydney, Devon, Kyle, Wes

* What we did last week
    * some documentation revision
        * README update
    * devon very close to merge features
        * issues with diff libraries
        * have one file act as interface for BSD license
        * focus on incremental changes

* What to do this week
    * testing coverage
    * finish up merge features
    * push new version to npm

# Client Meeting Wednesday, Apr. 1st, 2015, 2:50pm
### Present: Sydney, Devon, Ian, Wes

* What we did last week
    * move and edits work, colored correctly
    * radio buttons are ok -- for moves default to 'new' choice, don't let people duplicate their content
    * add mouseover or inline to show what colors mean

* What to do this week
    * npm push later tonight
    * testing coverage for merges and some more diff coverage
    * continue refactoring
    * update sphinx
    * fix up UI

# Client Meeting Wednesday, Apr. 29th, 2015, 2:50pm
### Present: Sydney, Devon, Ian, Kyle

* What we did last week
    * Javascript testing
    * README edit -- added user profile
    * git diff bug found
    * gathered more feedback

* What to do this week
    * make sure most current version of Git is being used RE: renaming bug
    * resolved feedback with improvements made 
    * remove redundant buttons
    * look into git bug

# Client Meeting Wednesday, May 6th, 2015, 2:50pm
### Present: Sydney, Devon, Ian, Kyle, Wes

* What we did last week
    * Only one column of diff buttons, defaults to keep, button available to revert
    * Git bug -- educated guess on how to tackle, use later version of Git
    * Updated docs

* What to do this week
    * presentation to peers next
    * next/last meeting on 5/20
    * use next week to look into bugs
    * email Wes with timeline for end of year
