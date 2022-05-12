If you made an SPM installation without using [this wiki page](https://gitlab.com/bultekdev/spm-projects/SharpPackageManager/-/wikis/Packages,-repositories-and-syntax) and [building guide here](https://gitlab.com/bultekdev/spm-projects/SharpPackageManager/-/wikis/Building-and-developing), then you may encounter an issue that looks like this:

## This wiki page will be outdated when v3.0 will be released

> ERROR: Can't find currentversions.txt, please create it and set it up!

This guide will help you with this problem.

1. Create ```C:\SPM\config\currentversions.txt``` file.
2. Fill it with ```placeholder, 1```
3. That was it!

* Note: if this guide didn't help you, please report it [here](https://gitlab.com/bultekdev/spm-projects/SharpPackageManager/-/issues) with the error screenshot, all your config and repo files (```C:\SPM\config\<repo>apps/versions.txt, C:\SPM\config\sources.txt, C:\SPM\config\currentversions.txt```