`LibReDE` is usually used in [Eclipse](https://www.eclipse.org/) with a visual GUI-Editor.
However, to automatically use it, this tool uses the provided command line interface by LibReDE.
To use that, the extractor needs a builded version of their [repository](https://bitbucket.org/librede/librede/src/master/).
The extractor tool will ask for the path of the builded LibReDE repository at runtime.

Details for installation in their [User Guide](https://se.informatik.uni-wuerzburg.de/fileadmin/10030200/user_upload/librede/LibReDE_UserGuide_01.pdf). (Look at Section 5 `Building and Running LibReDE from Console`)

Notes:
- Don't clone their repository too nested in your file structure, else paths may become too long.
- Stay at the master branch (or go to commit `f16c2c1`, depending whether they changed their repository)