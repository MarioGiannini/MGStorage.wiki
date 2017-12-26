<p>A connection string property on the COM object is used to identify the back end for the storage and to give it the required connection parameters.  The connection strings have a _provider_ option to identify the back end that should be used.  Each back end has specific connection string properties unique to it, including things like passwords and account keys.</p>
<p>
**Azure Connections**<br>
The azureblob provider gives access to the Azure Cloud blob storage service.  Options are:<br>
<table><tr><td>Provider</td><td>azureblob</td></tr>
<tr><td>Accountname</td><td>Your account name on Azure</td></tr>
<tr><td>Accountkey</td><td>Your account key on Azure</td></tr>
<tr><td>container</td><td>The desired default container</td></tr>
</table>
Example:
'provider=azureblob;accountname=mgstorage;accountkey=2F+Rsfetj8jgkoioljgfuo0765rghkl86yA==;Container=mgdemocontainer'<br>
</p>
<p>
**Amazon Connections**<br>
The amazons3 provider gives access to the Amazon S3 Cloud blob storage service.  Options are:<br>
<table><tr><td>Provider</td><td>amazons3</td></tr>
<tr><td>Accountname</td><td>Your account name on Amaon</td></tr>
<tr><td>Accountkey</td><td>Your account key on Amazon</td></tr>
<tr><td>container</td><td>The desired default container</td></tr></table>
Example:
'provider=amazons3;accountname=AKIAJVDE5G76W5GJDEMO;accountkey=wGN+B…Cz;container=mgtestcontainer'<br>
</p>
<p>
**FTP Connections**<br>
The ftp provider gives access to basic FTP servers.  Options are:<br>
<table><tr><td>Provider</td><td>ftp</td></tr>
<tr><td>Username</td><td>Your account name on ftp</td></tr>
<tr><td>Password</td><td>Your password on ftp</td></tr>
<tr><td>Server</td><td>The FTP server host name</td></tr></table>
Example:
'provider=ftp;Username=test;Password=password;Server=localhost';<br>
</p>
<p>
**File Connections**<br>
File connections allow for local storage on hard drives or shares.  It can be useful in testing code without actually performing updates and transfers against cloud services, but of course can also be used to work with files.
The ftp provider gives access to basic FTP servers.  Options are:<br>
<table><tr><td>Provider</td><td>file</td></tr>
<tr><td>BaseFolder</td><td>Base path for storing files.  Appears as ‘/’ to user</td></tr>
<tr><td>TinyFiles</td><td>Will create tiny files with text data.  Helpful for debugging when dealing with many very large files.  Not for production.</td></tr></table>

Example:
'provider=file;Basefolder=D:\temp\Test'
</p>