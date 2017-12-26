A connection string property on the COM object is used to identify the back end for the storage and to give it the required connection parameters.  The connection strings have a _provider_ option to identify the back end that should be used.  Each back end has specific connection string properties unique to it, including things like passwords and account keys.

**Azure Connections**<br>
The azureblob provider gives access to the Azure Cloud blob storage service.  Options are:<br>
<table><tr><td>Provider</td><td>azureblob</td></tr>
<tr><td>Accountname</td><td>Your account name on Azure</td></tr>
<tr><td>Accountkey</td><td>Your account key on Azure</td></tr>
<tr><td>container</td><td>The desired default container</td></tr>
</table>
Example:
'provider=azureblob;accountname=mgstorage;accountkey=2F+Rsfetj8jgkoioljgfuo0765rghkl86yA==;Container=mgdemocontainer'

**Amazon Connections**

The amazons3 provider gives access to the Amazon S3 Cloud blob storage service.  Options are:
Provider = amazons3
Accountname = Your account name on Amaon
Accountkey = Your account key on Amazon
container = The desired default container
Example:
'provider=amazons3;accountname=AKIAJVDE5G76W5GJDEMO;accountkey=wGN+B…Cz;container=mgtestcontainer'

**FTP Connections**
The ftp provider gives access to basic FTP servers.  Options are:
Provider = ftp
Username = Your account name on ftp
Password = Your password on ftp
Server = The FTP server host name
Example:
'provider=ftp;Username=test;Password=password;Server=localhost';

**File Connections**
File connections allow for local storage on hard drives or shares.  It can be useful in testing code without actually performing updates and transfers against cloud services, but of course can also be used to work with files.
The ftp provider gives access to basic FTP servers.  Options are:
Provider = file
BaseFolder = Base path for storing files.  Appears as ‘/’ to user
TinyFiles = Will create tiny files with text data.  Helpful for debugging when dealing with many very large files.  Not for production.
Server = The FTP server host name
Example:
'provider=file;Basefolder=D:\temp\Test'
