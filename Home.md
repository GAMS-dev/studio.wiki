# GAMS Studio

## Frequently asked questions (FAQ)

**Which platforms are supported?**

| Platform | Asset | Comment |
| --- | --- | --- |
| macOS | studio-x.y.z.dmg | clang build on High Sierra |
| Linux | studio-x.y.z.AppImage | gcc build delivered as [AppImage](https://appimage.org/) |
| Windows 32-bit | studio-x.y.z-x86.dmg | VS 2015 build on Windows 10 |
| Windows 64-bit | studio-x.y.z-x64.dmg | VS 2017 Community build on Windows 10 |



**How can I fix crashes of GAMS Studio when using the Open or Save dialog?**

As far as we know this issue is related to third party software, e.g. older versions of "Dell Backup and Recovery". We recommend to update, switch off or uninstall the software. 

**How can I get rid of drawing issues of GAMS Studio (like a missing menu bar after a GAMS Studio resize)?**

So far this issue has only been experienced on laptops with some Intel graphics chips. If your laptop has a second GPU try to tie GAMS Studio to the non Intel GPU or try the latest driver version of your Intel GPU.
