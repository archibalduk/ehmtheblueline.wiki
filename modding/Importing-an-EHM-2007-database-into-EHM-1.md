Eastside Hockey Manager 1 is compatible with Eastside Hockey Manager 2007 databases. You must use the `Convert` function in 1 in order to convert an EHM 2007 database into EHM 1 format.

There are three/four simple steps to importing a database:

1. Use an import_config.cfg file to apply any import settings you might need.
1. Copy the database into a new sub-folder of the `\data\database` folder located within the EHM 1 installation folder (e.g. `C:\Program Files (x86)\Steam\steamapps\common\Eastside Hockey Manager\data\database\YOUR EHM 2007 DB`).
1. Import the database using the `Convert` function in EHM 1.
1. OPTIONAL: Tidy up your imported database folder.

# STEP 1: Import_config.cfg
A database can be imported without an `import_config.cfg` file. In which case the game will import the data using the 2014\15 rule set and with a 2014\15 start date. If this is acceptable, then you can skip to step 2 below (i.e. “Copying your database to the Database folder”).

An example `import_config.cfg` file can be found in the `\data\database\historic 2006` folder. You can edit this file using Notepad (it is just a plain text file). Alternatively, you can create a fresh file using Notepad and saving it as `import_config.cfg`.

The two essential commands that you must use in the file are:

```
"START_YEAR" 2014
"DEFAULT_RULE_SET" 2014
```

The start year can be any year from 1970 (i.e. 1970\71) onwards.

The default rule set determines what rules and league structures will be used. This value can be either 2006 (i.e. EHM 2007 rules and structures), 2014, 2015 or 2016 (i.e. 2014\15, 2015/16 or 2016/17 rules and structures).

Optionally, it is possible to rename the league and tournament names on import (unlike EHM 2007, EHM 1 will accept renamed leagues):

`"CHANGE_COMP_NAME" "Old long name" "New long name" "New short name" "New abbreviation" "New regular season trophy name" "New playoff trophy name"`

Example:

```
"CHANGE_COMP_NAME" "Russian Superleague" "Kontinental Hockey League" "Kontinental Hockey League" "KHL" "Kontinental Cup" "Gagarin Cup"
"CHANGE_COMP_NAME" "Czech Elite League" "Czech Tipsport Extraliga" "Czech Extraliga" "" "" ""
```

Once you have finished setting up your `import_config.cfg` file, you should save it to the same folder as your EHM 2007 database `.dat` files.

Note that once the database has been imported, the `import_config.cfg` file no longer has any effect on the database. If you want to adjust the settings in `import_config.cfg` then you will have to re-import your EHM 2007 database.

# STEP 2: Copy the database to your \data\database\ folder
You should copy your EHM 2007 database files into a new sub-folder within your `\data\database\` folder:

[[/modding/images/import_an_EHM_2007_database_02.png|Image of database sub-folder structure]]

# STEP 3: Import the database using the Convert function in EHM 1
Load EHM 1 and click on `Database Editor -> Convert 2007 DB` from the main menu screen.

You will be prompted to select the EHM 2007 database to import. The start year is listed in brackets next to the name of each database. Click on `OK` and the game will start converting the database.

The process can take around 5 minutes. Once it is complete, you can select your imported database like usual from the `New Game` button.

# OPTIONAL: Tidy up your imported database folder
Unlike EHM 2007, the database in EHM 1 consists of a single database.db file along with the usual `.cfg` files. Once EHM 1 has finished importing your database, you can safely delete all of the `.dat` files together with `import_config.cfg`.