MGStorage is a COM Automation tool that provides a generic interface to the following file locations:
* Azure Blob Cloud Services
* Amazon S3 Cloud Services
* FTP File servers
* File system

With MGStorage you can perform operations like ‘get file’, ‘put file’, ‘rename file’ and more against a back end system without worrying about the complexities of dealing with the back end (Azure, Amazon, FTP, file).  Access to back end storage is through a connection string, like is common in ADO database connections.

MGStorage was created to address an issue where a program that used an older development tool needed access to Azure cloud services that would have required major recoding to upgrade.  Rather than provide cloud access with that older tool, cloud access was implemented in a COM automation component that the old tool supported.

Mario Giannini: http://www.mariogiannini.com

Note: If you're new to Azure or Amazon, they can be intimidating.  I suggest you sign up for trial accounts to give you a chance to play in your own sandbox to get an understanding how they work.