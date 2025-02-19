## Introduction
This is a help page made to guide you through some of the rough parts of the GUI for the first alpha release of Snark. I wanted to get this first alpha release as soon as I possibly could within this month, meaning that I had to make some tough decisions on whether I should leave a feature out or work on polishing it further. As a result some things like adding in new entries for games and compilers had been left half-baked. This wiki page will help you get around the limitations of said half-baked features.

## Adding Compilers

Currently, the GUI for compiler setup only has the option to set a custom path that Snark will use to search for a compiler, if your compiler isn't available in any of your Steam installations. If you want to add in other compilers, you'll have to manually edit compilers.json and compilers.txt in order to add a new one in. This section will teach you how to do that.

### How to add new compilers

To add a new compiler in, go to the folder you have Snark installed in and go to the save folder, in this folder you should find a bunch of JSON files and text files. Open up the _compilers.json_ file in the folder with a text editor (or preferably a code editor if you have one), once opened, the file should look like this:
```
{
    "compilers": {
        "GoldSRC": {
            "path": {
                "default": {
                    // Any path value that uses a list has multiple directories that Snark searches for,
                    // In the case of Windows, the 1st string is for 64-bit installs of Steam, while the 2nd one is for 32-bit installs.
                    "win32": [
                        "C:/Program Files (x86)/Steam/steamapps/common/Half-Life SDK/Model Tools/studiomdl.exe",
                        "C:/Program Files/Steam/steamapps/common/Half-Life SDK/Model Tools/studiomdl.exe"
                    ],
                    /*  I was planning on having MacOS support, but I decided against that since A. I don't have a Mac to test it on,
                        and B. Pretty much all modding tools that provide support for OSes other than Windows don't support Mac.*/
                    // For Linux, the 1st string is for the native version of Steam, the 2nd one is for Flatpak Steam and the 3rd one is for Snap Steam.
                    "linux": [
                        "~/.steam/steam/steamapps/common/Half-Life SDK/Model Tools/studiomdl.exe",
                        "~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/Half-Life SDK/Model Tools/studiomdl.exe",
                        "~/snap/steam/common/Steam/steamapps/common/Half-Life SDK/Model Tools/studiomdl.exe"
                    ]
                },
                "custom": ""
            },
            "type": "GoldSRC",
            "capabilities": {
                "fullbright": false,
                "flatshade": false,
                "1024px": false,
                "unlockedChrome": false,
                "cliptotextures": true
            },
            "disableEdit": true
        },
        "Svengine": {
            "path": {
                "default": {
                    "win32": [
                        "C:/Program Files (x86)/Steam/steamapps/common/Sven Co-op SDK/modelling/studiomdl.exe",
                        "C:/Program Files/Steam/steamapps/common/Sven Co-op SDK/modelling/studiomdl.exe"
                    ],
                    "linux": [
                        "~/.steam/steam/steamapps/common/Sven Co-op SDK/modelling/studiomdl.exe",
                        "~/.var/app/com.valvesoftware.Steam/.local/share/Steam/steamapps/common/Sven Co-op SDK/modelling/studiomdl.exe",
                        "~/snap/steam/common/Steam/steamapps/common/Sven Co-op SDK/modelling/studiomdl.exe"
                    ]
                },
                "custom": ""
            },
            "type": "Svengine",
            "capabilities": {
                "fullbright": true,
                "flatshade": true,
                "1024px": true,
                "unlockedChrome": true,
                "cliptotextures": false
            },
            "disableEdit": true
        }
    }
}
```
To add a new compiler, add a comma next to the curly bracket on the third-last line, select an entry and copy and paste the entry after the third-last line.

Once that's done, change the name of the new compiler to whatever you want, also make sure you change the default paths to where the compiler should be located, if it has multiple directories it can be found in, make it a list just like the path variables above, if not then you can just make it a singular string pointing to the compiler's location.

If you have copied the "Svengine" entry, you should change the "type" value to something else as the program uses the type value to change the listed parameters in advanced options if the type is "Svengine". If your compiler doesn't support 1024px textures or non 64x64 chrome textures, then change both the "1024px" and "unlockedChrome" values to "false" (you don't need to do anything with the other values as Snark doesn't use them as of now)

Once you're done, save your changes to compilers.json and open up 'compilers.txt' in any text editor, when the file is open you'll see this:
```
GoldSRC
Svengine

```
To get Snark to see your new compiler, you need to add the name of your compiler in a new line in this text file (please keep the empty line in the end as Snark may remove the entry for your compiler if you don't) it has to be the name of the compiler, capitals and all.

If you do everything and Snark doesn't open, that means you've formatted the compilers.json file wrong, open up the program with a terminal and it will tell you where it found the wrongly formatted line it had issues with. Otherwise, if Snark opens just fine, you should now see that the compiler you've addded manually has been detected by the program.

## Adding new games

To manually add new games, you'll have to follow the same steps for adding in new compilers, except the two files you need to edit will be 'profiles.json' and 'games.txt'.