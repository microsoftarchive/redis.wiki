Please follow these instructions to enable the crush dump report to be saved locally:

https://msdn.microsoft.com/en-us/library/windows/desktop/bb787181(v=vs.85).aspx

NOTE: set the folder path for the dump explicitly without using %LOCALAPPDATA% (for example c:\crashdumps)

Here is an example of how the registry key should look like:
![registry key](https://cloud.githubusercontent.com/assets/3206696/8451246/2bd56614-1fe2-11e5-866a-7deed045788c.png)

After a redis-server.exe crash, a .dmp file will be present in the crash dump folder, the name of the file will be redis-server.exe.1234.dmp (where 1234 is the process id of the redis-server.exe instance that crashed).

Please zip the .dmp file, upload it somewhere it can be shared (dropbox, your personal github, etc.)  and [report the issue](https://github.com/MSOpenTech/redis/wiki/Submitting-an-Issue).