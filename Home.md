# sftpClient

The sftpClient project is an effort to provide an object based mechanism for handling session and file interactions with a server in an easy to use and an easy to understand component native to ColdFusion.

The sftpClient project is built on top of the JSch Java library (which is the same library used for `<cfftp>`).  I created the component originally, because I was unable to connect to a SFTP server using `<cfftp>` and I could not figure out an easy way to import the host file.  sftpClient allows for automatic import of a SFTP host file, provided that a matching finger print is supplied. I was also able to use ColdFusion's `createDynamicProxy()` to create a component that implements the JSch interface to allow for capturing of log information for diagnostic purposes.

When I have some time I will do a full write up of all the available methods and how to use them, but if you review the main component, I believe you will find it self explanatory.
