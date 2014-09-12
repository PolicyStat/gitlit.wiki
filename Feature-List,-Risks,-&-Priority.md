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
This may be automatically done in the previous feature, more requirements gathering needs to be done before we can state more about this feature.
### Risks

### Priority


## View differences between revisions of a document
### Description
Users should see a well-defined and obvious diff between the old revision and the new revision, ideally rendering the HTML in a manner that lets them see the webpage before and after the change.
### Risks
There could be some difficulty with _how_ we note the changes, as color changes could be unnoticeable depending on what the CSS of the page is meant to be.
### Priority
3

If users can't see the differences between revisions of the document, then the tool doesn't really help with managing documents like Git very well, in fact, it might even be worse.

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

