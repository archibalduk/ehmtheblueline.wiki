The ```.col``` file is one of two text files that help Eastside Hockey Manager determine how to display custom skin sets. These files can be found in ```Eastside Hockey Manager\data\skins```.

This is a guide to the colourization changes that can be made via the ```.col``` file. This was originally posted by user Minstrel on The Blue Line.

**WARNING:**

1. If you start changing colours here it's very possible things will look horrible and detract not add to your skin. Many settings change colours in a handful ofplaces, keep in mind they may work in one situation but not in another.
1. The checking, testing, re-testing, re-checking and wrestling with the colour picker takes a LOT of time and effort to get right. It may drive you crazy.

**YOU HAVE BEEN WARNED!**

The ```.col``` file holds hex numbers allowing you to change the colour information for (mainly) text elements of your skin. There are 104 individual settings. In the file anything listed on a line that begins with a # isn't read by the game; it is essentially a comment/reference line.

Each line contains four numbers. The first the ID number and the following three determine the colour of that item. Those numbers can be obtained a colour picker in graphics software or by using an free online colour picker.

Select a colour and note the text boxes in the lower left that start with 'R', 'G' and 'B'. Plug those numbers into your ```.col``` file and that item will be coloured your new colour. Each number should be a value between 0 - 255. For example ```R 255, G 255, B 0``` is yellow.

Some colours are affected by overlays in the game so if things don't match up you'll know you have to compensate. I tried to note those where possible. 

The easiest way to check/test this is to have your game running with your skin loaded. You then make a change to your ```.col``` file in your text editor and save your changes. Go back to EHM, go to your game setup screen and switch back to the default skin. 

Now go back again to your setup screen but this time select your skin; this reloads your skin settings so you can check your changes. Check how your colour looks on all screens and in all situations it is used. 

# Contents of the ```.col``` file

### 1 UIC_TEXT_DEFAULT

Default text colour, obviously this is used in a bunch of places but here are just a few (if anyone wants to complete this feel free to post the list): 
Text of your menu items 

Text on your sidepanel 

Text to sides of your titlepanel, date on left side, GM and team name on right. 

Descriptors for player info page: Position, Height, Weight, Age, Checking, Form, Game Types (04-05 Regular Season, 04-05 Playoffs) etc. 

Player names on roster and in match view

### 2 UIC_TEXT_TEAM_OWNS_RIGHTS_ON_PLAYER

Roster colourization for players the team holds right for. 

### 3-7 LEAGUE_FATE_ items

These are the colourizations for the signifiers in the standings pages, they also will need to be set at a very dark level just as the CONFERENCE_COLOR setting below do. For example when a team qualifies for the playoffs in the space between their league rank and their team name a buttton shows that says 'Po' on it. These options effect those colours. 

### 8 LEAGUE_CONFERENCE_COLOR1 & 9 LEAGUE_CONFERENCE_COLOR2

Color of the button that is used in league standings page that has the team's ranking on it (1st etc.). The same buttons are used on the schedule 
pages and on the team progress comparison charts. In the NHL Color1 is the Eastern Conference and Color2 is the Western Conference. These buttons are lightened to a great degree by the game so your colours here will need to be very dark to start with, in the colour picker they'll look almost black (in theory that 'over-writing' is done by Item 35, but it doesn't seem to be functioning?) 

### 10 LEAGUE_PROGRESS_TEAM1 & 11 LEAGUE_PROGRESS_TEAM2

On the Progress Chart screen (when you click on one of the conference colour buttons), these colour the text that highlights the 1st and 2nd team. 

### 12 SELECTION_COLOR

Selection and overlay colour for sidebar and menu items text also colours text on stealth buttons that is displayed on mouseover. 

### 13 SELECTION_BACK_COLOR

No idea if this actually does anyhting, I think it's overwritten by something. 

### 14 SKIN_BUTTON_COLOR

(This description is in the default ```.col``` file) this is the same as the standard button graphic, for where graphic is not used in code (only a few times) 

### 15 TACTICS_JERSEY_LABEL_ENABLED & 16 TACTICS_JERSEY_LABEL_DISABLED

Colors text used to display player names in line views. If you aren't going to use a dark colour here you may want to lighten the 'tactic.png' file in the 'match' folder. The names of wingers display over the red lines of the faceoff circles and it can interfere with lighter text. Feel free to work with and/or use this version I used for my skin which is already lightened: 

### 17 TEAM_SCREEN_STAR_PLAYER

When you look at another team's roster, their three top players are designated with a * and their names are coloured by this setting. This has been changed to highlight these players on your own team too. 

### 18 TEAM_MONEY_ABOVE_ZERO & 19 TEAM_MONEY_BELOW_ZERO

Finances screen 

### 20 UIC_BUTTON_BACK & 21 UIC_BUTTON_TEXT

Colors for text on buttons 

### 22 UIC_TEXT_LABEL

* Scouting Screen: 'Scout ___ not assigned' 

* For player or staff searches: '# players found' 

* Budget overview: 'Total' and 'Player Budget' 

* 'H' or 'A' designations on season schedule 

* Text typed into search boxes

### 23 UIC_BUTTON_DISABLED

Text on Disabled buttons for when a button isn't active. This doesn't affect the shadowed out buttons style used for example by the two large 'Back' and 'Next' buttons at the bottom of the screen where the buttons dissapear leaving only the button text and an outline. This is used for example on the 'next unread' button on the News page. 

### 24 UIC_TEXT_BOLD
* Team report: best players (&quot;Best Shooter&quot;, &quot;Best Leader&quot; etc.) name colours 

* Highlighting colour for stats recorded in your current league on the 'Playing Career' player history screen. 

* Currently selected news item text 

* Color indicator of team player currently is located at in the 'Roster Management' view of your roster. (!!) Watch this because that is one of those pages that can have functionality problems resulting from colour changes!!!! 

The teams the player can be sent to use your #0 default text colour and the ones you cannot send them to (and player names of players that cannot be assigned anywhere) uses the #28 text disabled setting. This will likely be the one you'll have to compromise on and make it a strong/bright colour that can stand out from those you choose for #0 and #28 since they are used in a ton of places. 

### 25 UIC_TEXT_HIGHLIGHTED

* Player Info Page, Year's Stats box: Team name, Even Columns of player stats (GP, A, +/-, SOG, AvgRt) 

* League Schedule Displays: team's rink name and attendance of game 

* League Summary Information: beginning and end of season dates 

* 'Displaying All Messages' (or other filter info) header text in news 

* % of practice time allocation available 

* Match screen 'Home/Away Stats' pages: all stats except TOI 

* Roster Screens: Number of players dressed text

### 26 UIC_TEXT_ALT_HIGHLIGHTED

* Player Info Page, Year's Stats box: Odd columns of player stats (G, P, PIM, SH%) 

* League Summary Information: Team names, individual dates (playoff starts etc) 

* Game results in team schedule listing view 

* Player's Game Logs: Date, Team played, PIM and RAT.
 
### 27 UIC_TEXT_ALT_HIGHLIGHTED_2

* League Name text colour / 'Based In' column in player searches 

* Dashes/Line (------------) 
between team groups. The line for the NHL represents playoff qualification, for any leagues with relegation it is for those designations. 

* League Player Statistics: Color of statistic number row for stat you are sorting the list by. 

### 28 UIC_TEXT_DISABLED

* Headers text in player profile pages (the dark bars) 

* Assignment options not available in 'Roster Management' roster display 

* Non-selected team text in training camp scrimmage teams display.
 
### 29 UIC_TEXT_SUBTITLE

All text in the headers for screens. These are all the screen descriptor text displays, they're the biggest font on the screen. 

### 30 UIC_TEXT_HUMAN_CONTROLLED_ENTITY

This colour will be applied to the team name of yours and any other human-controlled teams in your league when displaying the league standings. 

### 31 UIC_TEXT_INFO_DISPLAY

NOTE: This covers tons of text in a huge amount of different locations. You have to click to a lot of screens to properly check this one. As you'll see as you continue down the list it also apparently overwrites a bunch of options. 

The main 'sticking point' will probably be that this is the text colour for almost all the text on the tactics screen except player names in the left-side column. It will even colour the name in that column for a player you select to add to a line. Ugh.  

* Tactics Pages: As above noted 

* Player Info Pages: Text colour used for stats listed in the 'Personal Details' and 'Status' sections, also three items in the next section: 'Form', 'Morale', 'Condition'. 'Bio' page headings. 

* Finances Screen, 'Overview' section: 'Income' and 'Expenditure' figures 

* Finances Screen, 'Salary Breakdown' section: Figures in that table 

* Personnel Screen: Job title 

* Staff Info Page: Coaching Style 

* Roster 'Contract Info' view: 'Expiry' and 'Rep.' figures 

* Individual team 'Schedule' listing: Dates, league type (Exhibition/NHL) 

* Buttons: Page number indicators for multiple-page screens 

* 'Next Game' view: description text: date, restrictions, 'Player X' is set for debut, etc. 

* Saved game information: 'File Name', 'Last Saved' etc. text colourization 

* Status Buttons Text: 'V' on 'Veteran' button, 'Wnt' on wanted button, others 

Note: considering that last item, this colour needs to work on the blue status button, so if you make this blue then you'll need to change the blue status button to compensate. 

### 32 UIC_PLAYER_AVERAGE_RATING

This one isn't for this display on player info pages, as that is covered by the next item, it is the colouring for the listing of average ratings on scouting report lists. 

### 33 UIC_PLAYER_STATS

Player Info Page Year's Stats box: 'GP' and 'Av R' stats 

### 34 UIC_VIRTUAL_STAFF

The colour of the names of 'grey players'; the players created by the game to complete a team's roster. 

### 35 & 36 UIC RIGHTMOST/LEFTMOST COLUMN RECOLOUR

Graeme recently helped me out with this one, thanks Graeme! The 'rightmost' option ends up being then answer to one that was driving me nuts. This is what allows you recolour the 'Points' button on the league standings display. That is the bright green button that has text represting the number of points a team has gained for the season. 

As I mentioned earlier it would seem to follow that the 'leftmost' option should be the 'overlay' colour that makes options 8 & 9 that create the similar buttons on the other side of the standings column showing league standing but it doesn't... so you'll still have to make those options very dark in order to compensate. 

### 37 UIC_RIGHTMOST_COLUMN_TEXT

Likewise with #36, it would seem this option should then change the colour of the text on the button coloured by #35 as it is also a 'UIC RIGHTMOST' option. But... it doesn't. 

### 38 UIC_NHL_RIGHTS & 39 UIC_CHL_RIGHTS

Team Roster: 'Other' page view, text colourization of team names 

### 40 UIC_PLAYER_POSITION ### 

Also used on other screens.

### 41 UIC_PLAYER_DOB

Born
 
### 42 UIC_PLAYER_WEIGHT & 43 UIC_PLAYER_HEIGHT

Team Roster: 'General Info' View

### 44 UIC_PLAYER_NAME

Not sure on this but I think it's over-drawn by your default text colour so in effect it doesn't change anything. 

### 46 UIC_PLAYER_FORM & 47 UIC_PLAYER_MORALE

Team Roster: 'Selection' View

### 47 UIC_PLAYER_SALARY & 48 UIC_PLAYER_STATUS & 49 UIC_PLAYER_CONTRACT_EXPIRY (Overwritten by #31) & 50 UIC_PLAYER_CONTRACT_CLAUSES & 51 UIC_PLAYER_CONTRACT_CLAUSE_ACTIVE

Team Roster: 'Contract' View

### 52 UIC_PLAYER_NATIONALITY

Color for nationalities when they are spelled out not symbolized by flags, for example on staff/player search listings. 

### 53 UIC_PLAYER_AGE

Team Roster: 'Other' page view, 'Waiver Eligibility' view

### 54 UIC_PLAYER_CLUB (overwritten by #31) & 55 UIC_PLAYER_BASED

Fast Find screens, scouting reports 

### 56 UIC_PLAYER_NOTE_TYPE & 57 UIC_PLAYER_NOTE_NOTE

These are both for display of notes on scouting report lists in the 'Notes' view. 

### 58 UIC_PLAYER_INT_CAPS & 59 UIC_PLAYER_INT_GOALS

International events played and goals, stats colour in player search listings. 

### 60 UIC_STAFF_JOB & 61 UIC_STAFF_COACHING_STYLE

Personnel List & Staff Info Page: overwritten by #31. 

### 62 UIC_ATTRIBUTE

Team Roster & Personnel Screens: 'Attributes' View 

### 63 UIC_PLAYER_CONDITION & 64 UIC_PLAYER_REPUTATION (overwritten by #31)

Team Roster: 'Other' page view 

### 65 UIC_TITLEBAR_TEXT_COLOUR & 66 UIC_TITLEBAR_BACK_COLOUR (background) & 67 UIC_TITLEBAR_TRIM_COLOUR (text outline colour)

These are the colourizations for your default titlebar. That is displayed any time there isn't specific team, league or player info to display. 

You can see this when you first start up the game, when you go to save a file, and as you'll see about a zillion times during this process, on the 'Game Setup' screen. 

== ITEMS 68-27: Player name colourizations for roster views ==

These settings aren't quite what you'd think... as you'll see below. 

### 68 UIC_PLAYER_IN_ON_TRY_OUT

I think this one actually does colour names for players in on tryout like Training Camp players.

### 69 UIC_PLAYER_OUT_ON_TRY_OUT

This is actually the colouring for your unsigned prospects list as an NHL team! 

### 70 UIC_PLAYER_IN_ON_LOAN

Color of NHL Prospects Playing in Canadian Juniors on that team's roster. 

### 71 UIC_PLAYER_OUT_ON_LOAN

NHL Prospects Playing in Juniors on NHL 'All Contracted' Roster view 

### 72 UIC_PLAYER_UNSIGNED_PROSPECT

This is actually for example on an NHL roster the colour for your 'All Contracted' players; your players currently at the AHL, ECHL, etc.  

### 73 UIC_TRAINING_TEAM_RED & 74 UIC_TRAINING_TEAM_BLUE & 75 UIC_TRAINING_TEAM_GREEN & 76 UIC_TRAINING_TEAM_WHITE

These are the colours for team designations in your training camp screen view. You click on the team's column and the words colour with this colour. That display either displays one of these colours or the colour from #28 for each team. 

### 77 UIC_COMPARE_COLOR_WORSE & 78 UIC_COMPARE_COLOR_SAME & 79 UIC_COMPARE_COLOR_BETTER

These are the colours for the buttons on your player comparison screen. 

IMPORTANT NOTE: These also are the colours used for the text in your practice 'attributes' view. 

Those greyed out looking stats on that page are a reflection of what you have your 'Same' option here set to. When a player's stats increase or decrease through practice those numbers will then be coloured by the 'better' and 'worse' settings. 

This is why the default looks 'washed out' in that display, because the default colour settings for these buttons are very light. 

I do suggest you use a shade of grey for you 'same' option or your practice screen can look fairly hideous. I made mine light grey so you could see the numbers a bit better. 

### 80 MATCH_SCREENS_FIRST_STAR_COLOR & 81 MATCH_SCREENS_SECOND_STAR_COLOR & 82 MATCH_SCREENS_THIRD_STAR_COLOR

Player name colourizations in match view for players that earned a 'star'. 

### 83 MATCH_SCREENS_EVENT_GOAL_COLOR & 86 MATCH_SCREENS_EVENT_PLAYER_INJURED_COLOR & 87 MATCH_SCREENS_EVENT_PENALTY_COLOR

Text colourizations for game events in game recap/summary text 

### 84 MATCH_SCREENS_EVENT_MISSED_PENALTY_COLOR & 85 MATCH_SCREENS_EVENT_SCORED_PENALTY_COLOR

These are the colours of the 'Goal' and 'Missed' rectangular buttons that show the results of shootouts. I have a longer explanation of this and the attributes options 88-91 in a separate guide 'Changing Shootout Result Colors'. I suggest though you change these as the deafults are hideous! I suggest a simple Green for goal Red for miss.

### 88 PROFILE_ATTRIB_LOW (1-6) & 89 PROFILE_ATTRIB_NORMAL (7-11) & 90 PROFILE_ATTRIB_GOOD (12-16) & 91 PROFILE_ATTRIB_EXCELLENT (17-20)

These are the colourizations used for the stat numbers on a player or staff's page. You can assign a colour for each of the four ranges I noted in parens above. 

Be careful to check that your colours here are different enough from each other. Close colours blend together making the display hard to read. I think the 'normal' and 'good' settings for the deafult skin have that problem. When there is a series of numbers like 11, 12, 11, 14, 15, 14, 11 you have to look very closely to notice that the 11's are a different colour than the others. 

I used red, orange, yellow and green for my skin. If you'd like to work from that scale I'll save you some time, here's the numbers I used: 

```
# PROFILE_ATTRIB_LOW 
88 211 72 85

# PROFILE_ATTRIB_NORMAL 
89 239 151 4

# PROFILE_ATTRIB_GOOD 
90 237 214 20

# PROFILE_ATTRIB_EXCELLENT 
91 48 454 48
```

If you don't like this option all you have to do is delete these four options in your file. #87 will be the end of your list. With no information listed your stats will display in your default text colour.