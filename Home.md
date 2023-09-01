Welcome to the WeBWorKChemistry wiki!

# Folder structure

- Everything will be in one repo.  
- The root folder will contain at least two subfolders: Macros and ProblemLibrary

Organizing this will allow this repo to be cloned into a WeBWorK installation (usually in the libraries folder).
You can then modify `localOverrides.conf` to point to the library and macros to their respective locations.  

The folder, ProblemLibrary, cannot be a root folder because all of the git files will show up in the Library Browser
of WeBWorK, greatly confusing non-programmer users.  The previous setup of having Macros and ProblemLibrary in 
their own repos showed this problem.  We will consider separating them when this library is more mature.

# Writing Problems using these macros

This section will contain links to other parts of the Wiki.  You can also browse them in the side menu.

[Creating a problem using InexactValue](https://github.com/WeBWorK-for-Chemistry/WeBWorKChemistry/wiki/Typical-WeBWorK-problem-with-InexactValue)