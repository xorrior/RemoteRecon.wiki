## Remote Recon Post-ex Capabilities

Remote Recon maintains some of the more common post-exploitation modules like the ability to take screenshots, keylogging, token impersonation, dll/shellcode injection, and powershell execution. Most of these capabilities are well documented elsewhere, so there it isn't necessary to cover them in detail here. Lets use the process injection and keylogging modules as examples to briefly cover how commands are tasked to the agent. 

All commands and their arguments are stored in the command and args key values respectively. Additional arguments are stored in the run key. Command results are not immediately returned but stored in the registry for retrieval at the user's discretion. 

#### Process Injection  

In this example will inject a shellcode wrapper that will stage an Empire implant. I'll skip details of generating the shellcode we need. If you're interested, you should check out this sweet [project](https://github.com/monoxgas/sRDI) from [@monogas](https://twitter.com/monoxgas). 

When executing the Invoke-ShellcodeInject function, the object returned will contain the ComputerName, command, and argument (ProcessId). Getting the results, only requires the Results switch.  

![ShellcodeInject](https://i.imgur.com/M1acPhF.png)  

![Empire-AgentRcvd](https://i.imgur.com/aWZEh7q.png)