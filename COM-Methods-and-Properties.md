Note that methods will throw exceptions for errors.  Methods should be wrapped in try/catch blocks.

**Property ConnectionString: String;**<br />
This is used to get or set the connection string to the back end. See Provider Connection Strings.

**Property    Connected: Boolean;**<br />
Returns true of the component is connected to the back end.

**Method Connect;**<br />
Used to connect to the back end service.

**Method SupportsContainers: Boolean**<br />
Returns true of the back end supports containers (buckets).

**Method ContainerExists(const Container: String): Boolean;**<br />
Returns true of the given container exists.

**Method CreateContainer(Container: String);**<br />
Creates a new container (bucket) named Container.

**Method GetContainerList: Integer;**<br />
Populates an internal list with a list of container names, returning the number found.  Use GetContainerCount to determine the number of containers in the internal list.  Use GetContainerName to retrieve a name from the list.

**Method GetContainerName(Index: Integer): String;**<br />
Use this method to retrieve a containername after calling GetContainerList to populate the internal container list.

**Method GetContainerCount: Integer;**<br />
Returns the number of containers from the last GetContainerList call.

**Method SelectContainer(Container: String);**<br />
Use this method to switch to a specific container. 

**Method GetFileList(const Path, Mask: WideString; IncludeSubfolders: WordBool): integer;**<br />
Populates an internal list of files and folder in Path that match the given Mask.  If IncludeSubFolders is true, then sub-folders are included.  Returns the count of items found.

**Method GetFileCount: Integer;**<br />
Returns the number of files cached in the last GetFileList.

**Method GetFileName(Index: Integer): String;**<br />
Gets the Filename (not path) of the given index in the list populated from GetFileList.

**Method GetFileFullPath(Index: Integer): String;**<br />
Gets the full filepath (with name) of the given index in the list populated from GetFileList.

**Method GetFileSize(Index: Integer): int64;**<br />
Gets the file size (with name) of the given index in the list populated from GetFileList.  Note that folders will have a size of zero.

**Method GetFileDate(Index: Integer): DATE;**<br />
Gets the file timestamp(with name) of the given index in the list populated from GetFileList.  Note that folders will have a size of zero.  The date is given in local time.

**Method IsFile(Index: Integer): Boolean;**<br />
Returns true of the given entry is a file.  If false, then the entry is a folder name.

**Method GetFolder: String;**<br />
Returns the current or working folder.

**Method SetFolder(const Folder: String);**<br />
Sets the desired folder.  Folder can be relative or absolute.

**Method DeleteFolder(const Folder: String; Recursive: Boolean);**<br />
Deletes the folder specified by Folder.  Will fail if the folder is not empty, unless you indicate Recursive as true.  Note that you can not delete the root folder.

**Method FileExists(const StorageFilename: String): Boolean;**<br />
Returns true if the given file exists.  StorageFilename may be a relative or absolute name.

**Method GetFile(const Storagefilename, DestLocalFilename: String);**<br />
Gets a file from the back end and copies it to a local file.

**Method PutFile(const Localfilename, DestStorageFilename: String); **<br />
Copies a local file to the back end service.

**Method DeleteFile(const Storagefilename: String);**<br />
Deletes the specified file from the back end.

**RenameFile(const StorageFilenameOld, StorageFilenameNew: String);**<br />
Renames a file on the back end. Note that on some back ends there is no rename operation.  The code will then do a copy and a delete of the old object, which may be expensive.

**Method CopyFile(const StorageFilenameOld, StorageFilenameNew: String);**<br />
Copies a file on the back end.  

**Method GetProperty(const Key: String): String;**<br />
Gets a property parsed from the connection string.  For example: P = Obj.GetProperty( “provider”);

**Method SetProperty(const Key, Value: WideString); safecall;**<br />
Sets a property value.  It's use depends on the back end.

**Method GetPath(const StorageFilename: WideString): WideString; safecall;**<br />
Returns the path of CloudStorageFile.
