# Features
## Initialize/Create a repository with a structured document
### Description
Users should be able to create a Git repository with Psychic-Octo-Robot by giving it an HTML document, and telling it to create the repository. The user should also be able to configure which remote (i.e. GitHub, vs. private Git repo) to create, as well as whether it should be public or private.
### Risks
This could run into issues with private repos, as users may have too many repos to have one document per repo, especially if they are going to be made private.

**Risk Level:** Medium (Large problem, not likely to happen as we are going to address it beforehand)
### Priority
1

This feature is necessary for any of the other features to work properly, since we need to set up the repo in such a way that all the other operations will be supported.

## Commit a new revision provided a new document
### Description
A user should be able to submit a new version of the document (with changes made as they desire) as a commit, and Psychic-Octo-Robot will convert that into the appropriate commit changes in Git.
### Risks
Having this work when branching off a section could be interesting, as it would require that certain sections be the only things that are changed. Though this should be handled neatly once the organization of the repo directory is decided.
**Risk Level:** Medium (Should be straightforward how to do it, but possible that there are issues that come up later)
### Priority
2

This feature is a linchpin feature, without this, the system doesn't really matter.

## Commit a new revision provided a changed subsection?
### Description

### Risks

### Priority


## View differences between revisions of a document
### Description

### Risks

### Priority


## Accept/Reject capability for merge conflicts
### Description

### Risks

### Priority


## Line-by-line Pull Requests
### Description

### Risks

### Priority


## Commit new revisions of a document to a branch
### Description

### Risks

### Priority

