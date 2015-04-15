This will be a basic guide on how to get started with Gitlit.

Begin by installing the package from NPM with:
npm install -g gitlit

To begin, create an initial repository off of an HTML document with:
gitlit init <file> <repo location> <repo name>

In this case:
<file> is the path to the file along with the file itself. [example: subFolder/htmlFile.html]
<repo location> is the location where the git repository containing the deconstructed file should be created. [example: subFolder/repos/]
<repo name> is the desired name of the repository. [example: htmlFileRepo]

From here, it's time to commit a modified file to the initialized repository:
gitlit commit <file> <repo location> <commit message>

In this case:
<file> is the path to the file along with the file itself. [example: subFolder/htmlFile.html]
<repo location> is the location where the git repository containing the deconstructed is. [example: subFolder/repos/]
<commit message> is the desired message to go with the commit of the file. [example: 'changed the page header']

Next up is to see the difference between the last commit and the previous one [in this example, the original init and the commit]:
gitlit diff <repo location> <output location>

In this case:
<repo location> is the location where the git repository containing the deconstructed is. [example: subFolder/repos/htmlFileRepo]
<output location> is the desired path to the diff folder. [example: diffFolder/]

Now navigate to the diff folder and into the sub-folder for the repository, and open diffDisplay.html
Use this to visually determine what to keep and what to revert to the previous version.
When you save the file, place it in a location in an easily by the interface.

Now that the difference tool has done it's job, there should be a diff file available from the previous step.
Run the merge command on the file to produce a merged file ready for commits:
gitlit merge <merge file> <output location>

In this case:
<merge file> is the location for the merged file from the previous step. [example: diffFolder/diffFile.json]
<output location> is the path to the file along with the file itself should be stored. [example: mergeFile.html]
The output file from this step should be stored with a commit command into the repo, however, it is perfectly valid on its own.

Now it's time to check out the file and have it put back together from the deconstruction in the repository:
gitlit write <repo location> <output file>

In this case:
<repo location> is the location where the git repository containing the deconstructed is. [example: subFolder/repos/htmlFileRepo]
<output file> is the path to the file along with the file itself should be located. [example: subFolder/htmlFile.html]
