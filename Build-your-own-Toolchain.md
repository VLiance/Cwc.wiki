First, when you set the variable {_wToolchain} in a .cwMake or .cwc file. Cwc will check for existence of the toolchain then is config file.

> _wToolchain : ([Server]/Author/Name[Type]/[Version])
###### Example:  
`-#Run Build.cwc -{_wToolchain}= VLianceTool/LibRT`

This will check for existence of LibRT, a C++ back-end compiler, in your Toolchain forder, then if not exist, it will be downloaded from Github.

