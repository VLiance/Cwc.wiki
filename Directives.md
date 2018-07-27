Directives are special commands inside argument, they begin with the hash symbol (#)
### List of directives:


***

#### #Copy 'Source' 'Destination'
Copy a file or all folder files to a destination

###### Example: 
`#Copy "obj/SrcFile.dll" "bin/"`

***
#### #Run'File.(cwc/bat/exe)'
Run a subscript

###### Example: 
`#Run "script.cwc"`

***
#### #Lauch'File.(cwMake)'
Lauch a makeFile, only one instance can be lauched at time

###### Example: 
`#Lauch "Build.cwMake"`

***
#### #If_HasIncluded  (inputs) :: (PassCmd)
Conditionally test is the file is in the dependence list

###### Example: 
`#If_HasIncluded "Things.h" :: #run makeThings.cwc`
