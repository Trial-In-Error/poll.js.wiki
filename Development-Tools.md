Using Grunt
---------------------------------
This project is built with grunt. Most files have two versions, one called `foo_dev`, and one called `foo`. Make edits to `foo_dev` and then, from the project directory, type `grunt` to have the edits moved into `foo` and formatted for deployment. This will minify javascript, remove comments from JSON, check line endings, etc. In other words, good stuff! Note that on Windows, you may have to type `grunt.cmd`. Additionally, if using `grunt watch`, the work done by `grunt` is done automatically.

* `grunt` or `grunt dist` does it all. Cleans log files, removes comments from package.json, checks line endings, lints source, and uglifies public javascript.
* `grunt v11n` concatenates, minifies, and readies the v11n (visualization) source code for use from the subtree located at `./v11n/`.
* `grunt cleaner` removes all log files and uglified public javascript. Note that this undoes the uglification of `grunt`.
* `grunt linter` lints all javascript files.
* `grunt ender` fixes all files' line endings to unix standard.
* `grunt watch` automatically lints, uglifies, etc., as files are edited.
	* Note that `grunt watch` is currently not supported, and is likely to break things! Don't use it unless you've fixed it!

Subtree Workflow
---------------------------------
The visualization (v11n) source code is managed using git subtree. This allows for pulling frm the visualization repository as well as pushing to it.
[creating the subtree](http://blogs.atlassian.com/2013/05/alternatives-to-git-submodule-git-subtree/)

	git remote add -f v11n https://github.com/whey86/vistool.git
	
	git subtree add --prefix public/v11n v11n master --squash
	
do work

	git add .
	
	git commit
	
update the subtree

	git subtree pull --prefix=public/v11n v11n master --squash
	
use split to create a new subtree history

	git subtree split --prefix=public/v11n --annotate="(split) " --rejoin
	
push that subtree history

	git subtree push --prefix=public/v11n v11n master --squash
	
deleting subtrees

	git rm -r v11n

Jade syntax highlighting
---------------------------------
If you use sublime, see [this conversation](https://raw.githubusercontent.com/miksago/jade-tmbundle/master/Syntaxes/Jade.tmLanguage) and [this file](https://raw.githubusercontent.com/miksago/jade-tmbundle/master/Syntaxes/Jade.tmLanguage).