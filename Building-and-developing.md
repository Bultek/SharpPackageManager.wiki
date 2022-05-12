## How to build

 1. Install Visual Studio 2022 Community with .NET Desktop Development Pack
 2. Install .NET 6 SDK
 3. Clone the repo
 4. Open The Repo in `Developer Command Prompt for VS 2022`
 5. Run `msbuild`
 6. Copy the output (`bin` folder)
 7. Now you should organise config files
 8. Create a `sources.txt` file in `C:\SPM\config`
 9. (optional) Fill the default repo `bultek-new, http://repo.bultek.com.ua/spm/apps.txt`
10. (alternative) Download the `mirrorlist-bultek` package [from here](http://repo.bultek.com.ua/spm/mirrorlist-bultek.zip) and unzip mirrorlist-bultek.txt file from it and set the !MIRRORLIST file in the `C:\SPM\config\sources.txt` file
11. Create a `currentversions.txt` file in `C:\SPM\config`
12. Fill the previously created file with `placeholder, 1`
13. You're good to go!

## Additional Development Notes

1. You can try to debug the app using VSCode/Other IDEs/Code Editors, but we recommend debugging SPM using [Visual Studio Community 2022](https://visualstudio.microsoft.com/thank-you-downloading-visual-studio/?sku=Community&channel=Release)

# Contributing

* Fork the repo
* Do something in the dev branch
* Create a merge request to the `dev` branch of this repo