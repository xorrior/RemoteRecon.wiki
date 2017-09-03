### Microsoft Visual Studio 2015/2017  

This project was built using VS 2015 but there shouldn't be any issues using 2017.
[Visual Studio Community](https://www.visualstudio.com/vs/community/)  

### Windows 7/8.1/10 SDKs  

All three SDK's are necessary for a successful build. 

1. [Windows 7 SDK](https://www.microsoft.com/en-us/download/details.aspx?id=3138)
1. [Windows 8.1 SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-8-1-sdk)
1. [Windows 10 SDK](https://developer.microsoft.com/en-us/windows/downloads/windows-10-sdk) 

### DotNetToJScript

This is used in a post build event for RemoteReconCore to convert the class library into a JScript payload. If you haven't  
checked this out, you need to!  

[GitHub Repo](https://github.com/tyranid/DotNetToJScript)

### Microsoft .NET v3.5/v4.0  

The RemoteReconCore and RemoteReconKS components target v3.5 of the .NET framework by default. To accommodate Windows 10, both of this components can be changed to target v4.0. 

[.NET v3.5](https://www.microsoft.com/en-us/download/details.aspx?id=21)  

[.NET v4.0](https://www.microsoft.com/en-US/Download/confirmation.aspx?id=17718)