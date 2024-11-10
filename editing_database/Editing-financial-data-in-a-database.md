# Editing the salary cap
This is a guide for editing databases. If you wish to edit a saved game [see here](https://github.com/archibalduk/ehmtheblueline/wiki/Editing-financial-data-in-a-saved-game).

## 1. Locate the database you wish to edit
The Premier Pivot Rosters can be found under `Steam\steamapps\workshop\content\301120\1428241604`. The TBL Rosters can be found under `Steam\steamapps\workshop\content\301120\567307051`. All of your Eastside Hockey Manager Steam Workshop items will be in the `Steam\steamapps\workshop\content\301120` folder structure.

If you are going to edit a database it is **strongly recommended** you move it to a folder under `Steam\steamapps\common\Eastside Hockey Manager\data\database\[folder name]` so that it is not overwritten by any future Workshop item updates. Whatever you name the folder is how it will show up in game for new game starts. 

## 2. Open the database in the EHM Editor
The latest version the EHM Editor can be downloaded via [The Blue Line](http://ehmtheblueline.com/editor) or [GitHub](https://github.com/archibalduk/Eastside-Hockey-Manager-Editor/releases).

Open your chosen database in the EHM Editor.

## 3. Edit the Financial Info settings
Navigate to `Competitions -> Finance Info` and select `National Hockey League`. The `Max Wage Budget` is the cap ceiling and the `Min Wage Budget` is the cap floor. You can update these values as needed.

[[/editing_database/images/edit_salary_cap_01.png|EHM Editor: Finance Info]]

## 4. Edit the Transfer Rules settings
Navigate to `Competitions -> Transfer Rules` and select `National Hockey League`. The `Salary Cap` is the cap ceiling and the `Salary Floor` is the cap floor. You can update these values as needed.

[[/editing_database/images/edit_salary_cap_02.png|EHM Editor: Transfer Rules]]

## 5. Save the database
Click on `File -> Save` to save your database.

# Restoring cap penalties
Cap penalties were removed from the Premier Pivot Rosters and TBL Rosters due to unfixed AI bugs regarding buyouts; e.g. [see this bug report as one example](https://community.sigames.com/forums/topic/562580-player-continuously-signed-and-dropped-immediately/).

## 1. Locate the database you wish to edit
The Premier Pivot Rosters can be found under `Steam\steamapps\workshop\content\301120\1428241604`. The TBL Rosters can be found under `Steam\steamapps\workshop\content\301120\567307051`. All of your Eastside Hockey Manager Steam Workshop items will be in the `Steam\steamapps\workshop\content\301120` folder structure.

If you are going to edit a database it is **strongly recommended** you move it to a folder under `Steam\steamapps\common\Eastside Hockey Manager\data\database\[folder name]` so that it is not overwritten by any future Workshop item updates. Whatever you name the folder is how it will show up in game for new game starts. 

## 2. Open the database in the EHM Editor
The latest version the EHM Editor can be downloaded via [The Blue Line](http://ehmtheblueline.com/editor) or [GitHub](https://github.com/archibalduk/Eastside-Hockey-Manager-Editor/releases).

## 3. Restore the cap penalty setting
Navigate to `Competitions -> Transfer Rules` and select `National Hockey League`. Then do each of the following:

### Extra Rules
Click on the `Extra Rules` tab. Set the following settings (you might have to add them via the `Add Item` button below the list of Extra Rules if you cannot see either of these settings):

- Contract buyout bracket 1 percentage cap hit: Set any value from 0 to 33
- Contract buyout bracket 2 percentage cap hit: Set any value from 0 to 66

[[/editing_database/images/restore_cap_penalty_01.png|EHM Editor: Extra Rules]]

### Flags
Click on the `Flags` tab. Set the `Contracts are Guaranteed` setting to `true`.

[[/editing_database/images/restore_cap_penalty_02.png|EHM Editor: Flags]]