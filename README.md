# DropperPOC

Hi! I made this project for fun.

If you were to actually use it I'd recommend bundling in the shellcode and obfuscating it. You also you can very easily dll sideload it into any .NET application with a Microsoft-signed executable to help avoid detections. For long term use I'd also look into slightly less known UAC bypass methods. It's also smart to have the payload itself set up more persistence methods.

You can find these applications with an API URL like [this][1], and then check for these requirements:
- The .dll coreclr.dll exists
- A signed executable and a DLL with the same name exist
- The above 3 files exist within the same directory
___
UAC bypass + persistence + shellcode injector PoC using fodhelper registry hijack.

**Features**
- UAC bypass via fodhelper + .pwn registry hijack
- Downloads shellcode from URL to systemprofile
- Shellcode injection into ctfmon.exe via remote thread
- Persistence via scheduled task (logon, highest privileges)
- Temporary ownership of protected folders

**Warning**  
For educational purposes only. Use responsibly.

**Setup**  
Update lines 119 and 241 with your payload URL and executable name.

**Build**  
Compile as DropperPOC.exe (Any CPU, .NET Framework) or dll sideload via dnSpy.

[1]: https://api.github.com/search/repositories?q=language:C%23+user:actions,aspnet,Azure,Azure-Samples,dotnet,microsoft,Microsoft-OpenSource-Labs,microsoft-search,microsoft365,MicrosoftDocs,microsoftgraph,MicrosoftLearning,OfficeDev,PowerShell,SharePoint,winjs,xamarin&sort=stars&order=desc&per_page=100&page=1
