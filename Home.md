**FileRenamer-WinForms** is a Windows Forms UI sample program demonstrating the use of [MassFileRenamer](https://github.com/mzh99/MassFileRenamer).

Program includes several sample C# script "snippets" demonstrating some common renaming scenarios.

Refer to MassFileRenamer for technical details.

**Technical Note**: the output lists and files produced by the program won't show files where it determines there is no name change. This is done for performance (and sanity) reasons. After all, why rename a file to its own name. 
For those inclined to see all file matches, this is a flag (`skipResultExactMatches`) passed to the `MassFileRenamer` constructor.