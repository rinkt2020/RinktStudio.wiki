Manage and manipulate files

[Copy file(s)](#)

[Move file(s)](#)

[Delete file(s)](#)

[Rename file(s)](#)

[Read text from file](#)

[Write text to file](#)

## Copy file(s)

Copy one or more files into a destination folder

### Input Parameters

Argument | Optional | Accepts	Default Value | Description
--- | --- | --- | ---
File(s) to copy | No | List of Files | The file(s) to copy. This can be a file path, or a variable containing a file, a list of files, a text path, or a list of text paths. Use the 'Get files in folder' action to populate a variable with a list of files
Destination folder | No | Folder | The destination folder for the copied files
If file exists | N/A | Do nothing, Overwrite | Specifies what to do if a file with the same name already exists in the destination folder

### Variables Produced

Argument | Type	 | Description
--- | --- | --- 
CopiedFiles | List of Files  | The copied file(s) as a list of files
Destination folder | No | Folder | The destination folder for the copied files
If file exists | N/A | Do nothing, Overwrite | Specifies what to do if a file with the same name already exists in the destination folder

### Exceptions

Exception | Description
--- | --- 
Source folder doesn't exist | Indicates that the source folder doesn't exist
Destination folder doesn't exist | Indicates that the destination folder doesn't exist
File not found | Indicates that the file doesn't exist
Can't copy file	| Indicates a problem copying the file


