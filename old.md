# GAMS Studio

## Frequently asked questions (FAQ)

**How to update the Launchpad (macOS) when GAMS Studio is not listed anymore?**

Run the following command to reset your Launchpad.

`defaults write com.apple.dock ResetLaunchPad -bool true; killall Dock`

**On Microsoft Windows GAMS Studio does not start because of missing DLLs. What should I do?**

Depending on your Microsoft Windows version some Visual C++ Redistributable dependencies might be missing. To solve the issue you have to install the Visual C++ Redistributable for Visual Studio package. This package is shipped with GAMS Studio and you find it at `<GAMS System Directory>/studio/vc_redist.x64.exe`.

**How can I fix crashes of GAMS Studio when using the Open or Save dialog?**

As far as we know this issue is related to third party software, which also uses Qt, e.g. older versions of "Dell Backup and Recovery". We recommend to updating, switching off or uninstalling the software. 

**How can I get rid of drawing issues of GAMS Studio on Windows?**  

So far the issue, of a missing menu bar after a GAMS Studio resize, has only been experienced on laptops with some Intel graphics chips. If your laptop has a second GPU try to tie GAMS Studio to the non Intel GPU or try the latest driver version of your Intel GPU.  
In some cases the driver has to be updated via `Panel->System and Security->System->Device Manager->Display Adapters->Intel HD Graphics ...->Update driver`.

**GAMS Studio freezes on startup and may crashes. What can I do?**  

There is probably a stale .lock file in the settings folder. Delete that manually and try starting Studio again.  
You can find the Studio settings at the following locations:
- Windows:  `C:\Users\USERNAME\AppData\Roaming\GAMS\`
- MacOS & Linux: `$HOME/.config/GAMS/`

Some this occurs on system with multiple graphics cards. Try to run GAMS Studio with a specific graphics card to solve the issue.