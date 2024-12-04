# Existing Resources Relevant to Contributing to R

This is a collection of resources on contributing to R that may be useful for reference when writing related content in the R Development Guide. Some of these are useful for contributors to refer to directly and they are cited directly in the guide. Others are outdated or take a different approach to what we would recommend to new contributors, so we do not cite them directly but store them here for reference.

## Development Life cycle

* [R (Core) Developer Page](https://developer.r-project.org/): A page maintained by the R Core Team gathering some of their ideas and plans for the R.

## Contributing

* [Contributing to GNU R](https://bookdown.org/lionel/contributing/): A guide by Lionel Henry on contributing to R, that uses Winston Chang’s [git mirror](https://github.com/wch/r-source) of the R sources and is written from the perspective of a macOS user.

## Testing
 
* [Mirror of R svn server with Github actions CI for testing patches](https://github.com/r-devel/r-svn). This is the mirror maintained by Jeroen Ooms and adopted by the R-devel GitHub organisation. We use this mirror in the R Development Guide.

## Bug Reporting/Review

* [Bug Reporting](https://www.r-project.org/bugs.html): the guide on the R Project webpage on what to do when you find a bug in R. This formed the basis of the [Reporting Bugs](https://contributor.r-project.org/rdevguide/ReportingBugs.html) chapter.
* [R can use your help reviewing bug reports](https://developer.r-project.org/Blog/public/2019/10/09/r-can-use-your-help-reviewing-bug-reports/index.html): a post from R Core about how contributors can help with bug review. This formed the basis of the [Reviewing Bugs](https://contributor.r-project.org/rdevguide/ReviewBugs.html) chapter.
* [Bugzilla mirror on GitHub](https://github.com/MichaelChirico/r-bugs): a mirror of bug reports on R's bug tracker. This is no longer updated and does not include th full bug information.
* Guides to finding the R or C code that does the main work of a function
    * [Access R Source](https://github.com/jennybc/access-r-source): a guide by Jenny Bryan. It covers R functions; S3 generics and methods, and functions calling compiled code.
    * [lookup package](https://github.com/jimhester/lookup#readme): a GitHub package by Jim Hester. Covers functions calling compiled code, as well as  S3 and S4 generics and methods.