# GAMS Studio

## Frequently asked questions (FAQ)

**Which platforms are supported?**

| Platform | Asset | Comment |
| --- | --- | --- |
| macOS | studio-x.y.z.dmg | clang build on High Sierra |
| Linux | studio-x.y.z.AppImage | gcc build delivered as [AppImage](https://appimage.org/) |
| Windows 32-bit | studio-x.y.z-x86.dmg | VS 2015 build on Windows 10 |
| Windows 64-bit | studio-x.y.z-x64.dmg | VS 2017 Community build on Windows 10 |

**On Microsoft Windows GAMS Studio does not start because of missing DLLs. What should I do?**

Depending on your Microsoft Windows version some Visual C++ Redistributable dependencies might be missing. To solve the issue you have to install [Visual C++ Redistributable for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145) or [Visual C++ Redistributable for Visual Studio 2017](https://www.visualstudio.com/downloads/).

**On Microsoft Windows GAMS Studio does not start because of missing DLLs. What should I do?**  
Depending on your Microsoft Windows version some Visual C++ Redistributable dependencies might be missing. To solve the issue you have to install [Visual C++ Redistributable for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145) or [Visual C++ Redistributable for Visual Studio 2017](https://www.visualstudio.com/downloads/).

**How can I fix crashes of GAMS Studio when using the Open or Save dialog?**  
As far as we know this issue is related to third party software, e.g. older versions of "Dell Backup and Recovery". We recommend to update, switch off or uninstall the software. 

**How can I get rid of drawing issues of GAMS Studio (like a missing menu bar after a GAMS Studio resize)?**  
So far this issue has only been experienced on laptops with some Intel graphics chips. If your laptop has a second GPU try to tie GAMS Studio to the non Intel GPU or try the latest driver version of your Intel GPU.  
In some cases the driver has to be updated via `Panel->System and Security->System->Device Manager->Display Adapters->Intel HD Graphics ...->Update driver`.

**GAMS Studio freezes on startup and crashes after ~30 seconds. What can I do?**  
There is probably a stale .lock file in the settings folder. Delete that manually and try starting Studio again.  
You can find the Studio settings at the following locations:
- Windows:  C:\Users\USERNAME\AppData\Roaming\GAMS\
- MacOS & Linux: $HOME/.config/GAMS/