# This wiki page will be outdated when v3.0 will be released
# Packages and repositories

## How to create a package

* Create a folder with needed files
* Create `AppData.spmdata` file
* Fill it using `config files syntax`
* 3 things can be modified!
  1. Type (`exe`, `zip` and `configfile`) (e.g `type, zip`, `type, exe`)
  2. Executables/Config files (Optional in zip type as shortcut paths (Only one shortcut can be created, for now, we will improve this in new versions), required in exe type, used as an installer) (e.g `exe, C:\SPM-APPS\funnimonkeyframework\funnimonkeyframeworkinstaller.exe` or `C:\SPM-APPS\funnimonkey-mirrorlist\funnimonkeymirrorlist.txt`)
  3. Even though the `exe` option exists in the `configfile` type, it's being used as the config file which will be copied to the `C:\SPM\config\` folder.
* `exe` type just launches the specified executable (kinda reminds v1.x.x versions)
* `zip` type extracts contents of the archive to `C:\SPM-APPS\<Package-Name>`
* `configfile` type copies speciefied files to `C:\SPM\config\`

## Syntax of config files and appkits

* Config files
  1. apps.txt and versions.txt are highly connected
  2. It means that even if your app won't support a built-in update feature, its name has to be in the versions file
  3. Also, if your app is in the 17th line in the apps file, it also has to be on the 17th line in the versions file
  4. apps.txt should be filled with `app-name, download link.zip`
  5. The base of the syntax is `name, value`
  6. If the syntax is broken the app WILL have issues!
  7. Since v2.4.0 - you can add `!MIRRORLIST=*mirrorlist file.txt*` to sources.txt
  8. Since v2.4.0 - you can add !MIRRORURL</yourpackage.zip> to apps.txt file on your server. This will tell the SPM client that you have a mirror for this package.
* AppKits and mirrorlists
  1. Just arrange the apps/mirrors in a txt file (e.g magic.txt)
  2. All apps have to be in their line

## How to setup a repo

1. Use a web hosting (or GitHub pages)
2. create an apps.txt file on your server
3. create a versions.txt file on your server
4. Set up both files using the SPM config syntax
5. Add the repo to the `C:\SPM\config\sources.txt` file
6. The repo should end with `/apps.txt` in the `sources.txt` file
7. You're done!