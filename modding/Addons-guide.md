This guide explains how and where to install addons for Eastside Hockey Manager 2005, 2007 and 1. It also sets out file naming convensions, image dimensions, etc for creating new addons for the game.

All of the folder paths below are with reference to the EHM installation folder. For example, reference to `\data\pictures\backgrounds\clubs` essentially means `C:\Program Files (x86)\Steam\steamapps\common\Eastside Hockey Manager\data\pictures\backgrounds\clubs` (assuming that your EHM 1 installation is located in the default Steam path). Further details on [how to find your EHM 1 installation folder](#how-to-find-your-ehm-1-installation-folder) can be found in the section below.

# How to find your EHM 1 installation folder
Typically your EHM 1 installation folder will be found at `C:\Program Files (x86)\Steam\steamapps\common\Eastside Hockey Manager` unless you selected a custom location when installing.

You can find the installation in Steam as follows:

1. Launch Steam and click on the `Library` button.
1. Find the entry for Eastside Hockey Manager from the left-hand side of the screen and right-click on it.
1. Click on `Properties`.
1. A `Properties` window will pop-up. Click on `Local Files` and then `Browse Local Files`.
1. You will now be presented with your EHM 1 installation folder.

# Background images

## Awards

| | |
|--|--|
|Folder path:|`\data\pictures\backgrounds\awards`|
|File format:|.png|
|Sub-folders:|There should not be any sub-folders in the `awards` folder.|
|File name format:|Name of award as shown in the database. E.g. `national hockey league conn smythe trophy.png`|

## Clubs

| | |
|--|--|
|Folder path:|`\data\pictures\backgrounds\clubs` (clubs)<br/>`\data\pictures\backgrounds\nations` (national teams)|
|File format:|.png|
|Sub-folders (NA):|North American club images should be placed in a sub-folder matching the name of their league. E.g. `\data\pictures\backgrounds\clubs\american hockey league\hartford wolf pack.png`|
|Sub-folders (RoW):|Non-North American club images should be placed in a sub-folder matching the name of their nation. E.g. `\data\pictures\backgrounds\clubs\great britain\belfast giants.png`|
|File name format:|Name of club as shown in the database. E.g. `philadelphia flyers.png`<br/>National teams use the nation's three letter abbreviation as shown in the database. E.g. `can.png`|

## Competitions

| | |
|--|--|
|Folder path:|`\data\pictures\backgrounds\comps`|
|File format:|.png|
|Sub-folders:|There should not be any sub-folders in the `comps` folder.|
|File name format:|Name of competition as shown in the database. E.g. `national hockey league.png`|

# Databases

| | |
|--|--|
|Folder path:|`\data\database`|
|Sub-folders:|Each database should be placed within a sub-folder. The name of the sub-folder will be shown as the database name in EHM when starting a new game.|

*Note: EHM 2004 and EHM 2005 do not support sub-folders. Instead, the database files must be placed directly in the `\data\database` folder.*

# Face pictures
*Note: EHM also supports `.ehg` file extensions for player and non-player images. These are simply `.png` images with a different file extension.*

## Players

| | |
|--|--|
|Folder path:|`\data\pictures\players`|
|File format:|.png or .jpg (.png takes precedence)|
|Sub-folders:|There should not be any sub-folders in the `players` folder.|
|File name format:|Name of player and date of birth (in d_m_yyyy format) as shown in the database. Spaces must be replaced with an underscore. E.g. `Alexander_Ovechkin_17_9_1985.png`|

## Non-players (staff)

| | |
|--|--|
|Folder path:|`\data\pictures\nonplayers`|
|File format:|.png or .jpg (.png takes precedence)|
|Sub-folders:|There should not be any sub-folders in the `nonplayers` folder.|
|File name format:|Name of non-player and date of birth (in d_m_yyyy format) as shown in the database. Spaces must be replaced with an underscore. E.g. `John_Tortorella_24_6_1958.png`|

# Logos

Each of the `logos` folders mentioned below supports four sizes of logo:

|Type|Dimensions (width x height)|E.g. where used|
|--|--|--|
|Huge|300 x 120|General manager selection screens|
|Large|120 x 70|Titlebar at the top of the screen|
|Medium|80 x 45|Calendar-style schedule views|
|Small|50 x 19|Schedule/score lists|

## Awards

| | |
|--|--|
|Folder path:|`\data\pictures\logos\awards\huge`<br/>`\data\pictures\logos\awards\large`<br/>`\data\pictures\logos\awards\medium`<br/>`\data\pictures\logos\awards\small`|
|File format:|.png|
|Sub-folders:|There should not be any sub-folders in the `huge`, `large`, `medium` or `small` size folders.|
|File name format:|Name of award as shown in the database. E.g. `national hockey league conn smythe trophy.png`|

## Clubs

| | |
|--|--|
|Folder path (clubs):|`\data\pictures\logos\clubs\huge`<br/>`\data\pictures\logos\clubs\large`<br/>`\data\pictures\logos\clubs\medium`<br/>`\data\pictures\logos\clubs\small`|
|Folder path (national teams):|`\data\pictures\logos\nations\huge`<br/>`\data\pictures\logos\nations\large`<br/>`\data\pictures\logos\nations\medium`<br/>`\data\pictures\logos\nations\small`|
|File format:|.png|
|Sub-folders (NA):|Within each size folder, North American club images should be placed in a sub-folder matching the name of their league. E.g. `\data\pictures\logos\clubs\large\american hockey league\hartford wolf pack.png`|
|Sub-folders (RoW):|Within each size folder, non-North American club images should be placed in a sub-folder matching the name of their nation. E.g. `\data\pictures\logos\clubs\large\great britain\belfast giants.png`|
|Sub-folders (Road logos):|Road/away logos can be added by adding an `away` sub-folder within the relevant competition/nation sub-folder. E.g. `\data\pictures\logos\clubs\large\american hockey league\away\hartford wolf pack.png` or `\data\pictures\logos\clubs\large\great britain\away\belfast giants.png`|
|File name format:|Name of club as shown in the database. E.g. `philadelphia flyers.png`<br/>National teams use the nation's three letter abbreviation as shown in the database. E.g. `can.png`|

## Competitions

| | |
|--|--|
|Folder path:|`\data\pictures\logos\comps\huge`<br/>`\data\pictures\logos\comps\large`<br/>`\data\pictures\logos\comps\medium`<br/>`\data\pictures\logos\comps\small`|
|File format:|.png|
|Sub-folders:|There should not be any sub-folders in the `huge`, `large`, `medium` or `small` size folders.<br/><br/>However, it is permissible to have a `national hockey league` sub-folder within each size folder for each conference logo. E.g. `\data\pictures\logos\comps\large\national hockey league eastern conference.png`. It might be possible to use this same method for other leagues' conferences but this has not been tested.|
|File name format:|Name of competition as shown in the database. E.g. `national hockey league.png`|

# News images

News images are alternative images shown for news items relating to the award, club, competition or player in question. If there isn't any news image present then the game will use the standard logo or player picture from the above.

## Awards

| | |
|--|--|
|Folder path:|`\data\pictures\news\awards`|
|File format:|.png|
|Sub-folders:|There should not be any sub-folders in the `awards` folder.|
|File name format:|Name of award as shown in the database. E.g. `national hockey league conn smythe trophy.png`|

## Clubs

| | |
|--|--|
|Folder path:|`\data\pictures\news\clubs` (clubs)<br/>`\data\pictures\news\nations` (national teams)|
|File format:|.png|
|Sub-folders (NA):|North American club images should be placed in a sub-folder matching the name of their league. E.g. `\data\pictures\pictures\news\clubs\american hockey league\hartford wolf pack.png`|
|Sub-folders (RoW):|Non-North American club images should be placed in a sub-folder matching the name of their nation. E.g. `\data\pictures\pictures\news\clubs\great britain\belfast giants.png`|
|Sub-folders (Sets):|Alternative logos can be added by adding an `set 1` and `set 2` sub-folder within the relevant competition/nation sub-folder. E.g. `\data\pictures\news\clubs\large\american hockey league\set 1\hartford wolf pack.png` or `\data\pictures\news\clubs\news\great britain\set 2\belfast giants.png`|
|File name format:|Name of club as shown in the database. E.g. `philadelphia flyers.png`<br/>National teams use the nation's three letter abbreviation as shown in the database. E.g. `can.png`|

## Competitions

| | |
|--|--|
|Folder path:|`\data\pictures\news\comps`|
|File format:|.png|
|Sub-folders:|There should not be any sub-folders in the `comps` folder.|
|File name format:|Name of competition as shown in the database. E.g. `national hockey league.png`|

## Players

| | |
|--|--|
|Folder path:|`\data\pictures\news\players`|
|File format:|.png or .jpg (.png takes precedence)|
|Sub-folders:|There should not be any sub-folders in the `players` folder.|
|File name format:|Name of player and date of birth (in d_m_yyyy format) as shown in the database. Spaces must be replaced with an underscore. E.g. `Alexander_Ovechkin_17_9_1985.png`|

# Rinks

## Board images

### Classic 2D view
| | |
|--|--|
|Folder path:|`\data\pictures\rinks\boards`|
|File format:|.png|

### Zoomed 2D view
| | |
|--|--|
|Folder path:|`\data\pictures\rinks\boards\zoomed`|
|File format:|.png|

## Faceoff logos

Rink faceoff graphics are split up into five separate elements: There is one centre face-off circle element and then an element for each of the four corner face-off circles on the rink. All of these elements are optional; so you can have one custom element for a club's rink or all five. If there isn't a custom element for a particular part of a club's rink, the default design will be used for that element.

The images should be in the following format:

|Position|Format|Example|
|--|--|--|
|Centre face-off circle|`team_name.png`|`dallas stars.png`|
|Upper left circle|`team_name_b1.png`|`dallas stars_b1.png`|
|Upper right circle|`team_name_b2.png`|`dallas stars_b2.png`|
|Lower left circle|`team_name_b3.png`|`dallas stars_b3.png`|
|Lwoer right circle|`team_name_b4.png`|`dallas stars_b4.png`|

### Classic 2D view
| | |
|--|--|
|Folder path:|`\data\pictures\rinks\faceoff`|
|File format:|.png|
|Dimensions:|100 x 100|
|Sub-folders:|There should not be any sub-folders in the `faceoff` folder except for the `zoomed` sub-folder.|
|File name format:|See above. E.g. `dallas stars_b4.png`|

### Zoomed 2D view
| | |
|--|--|
|Folder path:|`\data\pictures\rinks\faceoff\zoomed`|
|File format:|.png|
|Dimensions:|150 x 150|
|Sub-folders:|There should not be any sub-folders in the `zoomed` folder.|
|File name format:|See above. E.g. `dallas stars_b4.png`|

## Shot chart

| | |
|--|--|
|Folder path:|`\data\pictures\rinks`|
|File format:|.png|
|Dimensions:|468 x 232|
|Sub-folders:|There should not be any sub-folders in the `rinks` folder other than `faceoff` and `zoomed` above.|
|File name format:|Name of club as shown in the database. E.g. `dallas stars.png`|

# Skins

Skins belong in a sub-folder of `\data\skins`. Each sub-folder contains the files for an individual skin. The way the skin is named in the game depends on the name of that skin's `.SKN` file. That file provides a directory for the game to find the pieces that make up the skin. The file that tells the game information about colorizations specific to that skin (mainly text) has a `.COL` extension. These two text files belong in the `skins` folder itself. So, for a skin named TBL the skins folder located here: `\data\skins` would include a sub-folder named `TBL` and two text files, one named `TBL.skn` and another named `TBL.col`.

# Sounds
| | |
|--|--|
|Folder path:|`\data\sounds`|
|File format:|.wav|
|Sub-folders:|Club-specific goal horns belong in the `horns` sub-folder.|
|Faceoff music:|Use the name format `music[x].wav` where `[x]` is a number starting at 1. E.g. `\data\sounds\music1.wav`|
|Goal horns (generic):|The home goal horn is `\data\sounds\goal1.wav`. The road goal horn is `\data\sounds\goal2.wav`|
|Goal horns (clubs):|Name of club as shown in the database. E.g. `\data\sounds\horns\dallas stars.wav`|


# Titlepanels (EHM 2007)

| | |
|--|--|
|Folder path:|`\data\pictures\logos\clubs\background\`|
|File format:|.png|
|Dimensions:|400 x 98|
|Sub-folders (NA):|North American club images should be placed in a sub-folder matching the name of their league. E.g. `\data\pictures\pictures\logos\clubs\background\american hockey league\hartford wolf pack.png`|
|Sub-folders (RoW):|Non-North American club images should be placed in a sub-folder matching the name of their nation. E.g. `\data\pictures\logos\clubs\background\clubs\great britain\belfast giants.png`|
|File name format:|Name of club as shown in the database. E.g. `philadelphia flyers.png`<br/>National teams use the nation's three letter abbreviation as shown in the database. E.g. `can.png`|
