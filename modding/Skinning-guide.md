Skinning Eastside Hockey Manager is much easier once you know what elements are made up of what pieces and where those pieces are stored by the game. Since these are graphic elements I thought it best to put together a graphic guide to not only help describe the game elements to you but show them to you as well. That was the thinking behind my creating this Skinning Guide Walkthrough. 

Each of the five 'pages' of the guide address certain game elements. They include screenshots/examples/clips of what each element looks like on the game screens. They also include explanitory text and illustration of the composition and function of each piece. Here I'll go into a bit more detail in walking you through the content of the five pages of the guide talking more about what to keep in mind when making your own skins, tips and tricks I've figured out and cautionary tales to keep you from going crazy while manipulating all these little pieces. 

One thing to keep in mind is never underestimate the usefullness of an obnoxious test color. If you're not sure if you have the right set of buttons take one of the pieces of the button and color the whole thing bright neon green. If you load up your skin (change to another skin, then change back to yours again) and see that the button you wanted to change has one bright neon green corner you've got the right set! That was the process I used to track down the majority of these. The key to a good final product is testing testing and more testing. Thoroughly check each element you change, keeping in mind changing a button graphic for example may effect button of varying sizes on multiple screens. Test as you go along and you'll be fine. 

Good luck and feel free to ask me if you get stuck! 

-Minstrel 

# Getting Started

Before looking at the guide let's get to the basics of how to set up your skin and how it will function. 

These elements are all located in your 'data' folder in the 'skins' subfolder. 
I suggest working from the 'ehm_default' skin folder as that is the skin I used for the screensots in the guide. 

In order to craft your own skin, make a copy of the 'ehm_default' folder and rename it with your new skin's name. For our purposes let's just rename it 'newskin'. 

You also need to copy the ehm_default.col and ehm_default.skn text files and rename them for your skin. In our case we'll rename them 'New Skin.col' and 'New Skin.skn'. The name of these files determine what is displayed in the game's skin selection menu on the Game Options screen. 

Now that we've renamed it this skin will show up as 'New Skin'. 

These two text files guide EHM, telling it how to display your custom elements within the game. The .skn file is a representation of your file directory, it tells the game where to look for the files it needs to display. 

The .col file contains color codes that can be used to change default game colorizations. (I'll give an example of how this works on the second page of the guide and there is also a full guide to it's options also available at TBL) 

You'll need to open these files in a text editor and change the first part of each line to reflect the name of your skin folder. 

For example, here's what the first line of the .skn file is: 

```
# progress bar

1 ehm_default\progress\
```

Since your files are in a folder named 'newskin' you need to change the first 
part of each line to look like this instead: 

```
# progress bar
 
1 newskin\progress\
```

Each instance of 'ehm_default' needs to be changed to 'newskin' (or whatever 
the name of your skin folder is). This will tell the program that when it needs to find an element of your skin to look in the 'newskin' folder. 

Now that we have the game set to accept your customized elements let's start working through where you find those elements and what they do in the game. All file location references I list here all start in your main skin folder ('newskin' or whatever you've chosen to name your skin folder). 

# Page One: Standard Elements

The first page of the guide is a collection of many of the game's standard elements. There's a ton of info on this page I know, but let's just work through it left to right following it's four columns and you'll see how it all works. 

First up is a clipping of a player's information page. If you click on a player's name in the game this is what is displayed. Here's the elements mentioned and their file names/locations: 

## Navigational arrows

icons/next.png icons/back.png 

These player icons are found in the 'logos' folder, they display if the game doesn't have a custom picture of the player. They're named by position. 

The icon displayed here is for a right-handed goalie so that file is 'goalie.png'. Each icon has a second version that ends in '_over.png', this file is displayed for a left-handed player. So, if this were a left-handed goalie it would instead display 'goalie_over.png'. 

So for each position if the player is right handed the file is 'position.png' and the icon for a left-handed player at that postion is then 'position_over.png'. 

## Sidebar Files

The common area that is displayed on the left side of each screen is the 'sidebar'. It is made up of three pieces and they are located in the 'interface' folder's 'sidebar' subfolder. 

Between the top two green lines here is 'sidebar_top.png'. 

The darkened bottom piece, with the 'Roster' through 'Next Game' options is 'sidebar_bot.png'. 

The portion between is created by repeating the 'sidebar_mid.png' file as many times as it needs to cover the space. There are many of these files, I refer to them as 'replicated files' and I give them a '(r)' designation throughout the guide. This is one of the few that you can 'cheat' on though; You can instead create an image here by creating a sidebar_mid.png file sized to 170x101 px exactly. This is how in my Minstrel Metal: Etched Steel skin I put team logos in this section as add-ons. Thanks to Jeff Riddolls for figuring this one out putting together his HNIC skin from this guide! 

Let's keep working our way down; below the orange line is the footer area. The footer is the light blue bar area that carries accross the bottom of each screen. 

The files that make up the footer are also found in the 'interface' folder, but in the 'footer' subfolder. 

The left piece of the footer is a bit odd, it is created by the file found here: 

interface/footer/titlepanel_left.png 

Early on the footer ran continually from the left side of the screen to the right, but it is now divided up. I think it looks much better but it leaves us with an odd piece here to compensate. The left piece of the footer now 
completes the bottom portion of the sidebar, then it begins the left piece of the footer. The actual area created by the 'titlepanel_left.png' file is outlined here in orange. 

The footer then carries accross the bottom of the screen via the 'titlepanel_mid.png' replicated file. The right end of the footer is created by the 'titlepanel_right.png' file. 

Two other displays are contained within the footer area: 

The icons at the bottom of the sidebar are located in the 'notification' folder. 

When you load a game or are processing a turn the footer displays the progress bar. The files that make up this display are in the 'progress' folder. The 'empty' variations create the frame while the 'full' versions create the progress bar that fills the frame from left to right. 

Now some new advanced options that I figured out for use in my Metal skins. I'm not sure if I'd ahve ever figured these ones out if it wasn't for SI's own &quot;Big G&quot; Graeme Kelly who helped me out with where these graphics were stored. As you'll see it's not exactly straightforward... thanks Big G!!! 

Okay, there is a lot of onscreen text that pretty well covers this section but let me clarify one thing I guess. There are three sections of the sidebar. Each of these three sections has their own set of graphics for higlighting and underlining and all three sets of files are named the same way. The only difference is that the top section (with 'See Also' and 'Action') is in a folder within the 'button' (yeah, I know... why the button folder??) folder called 'action', the middle with 'Profile' etc is in the 'tab' folder (again... ??) and the bottom section with 'Roster' through 'Next Game' (the section darkened on the guide page) is found in the 'quick' folder as they are the 'quick links' I guess. A little quick chart: 

```
------------ 
action 
------------ 


tab 


------------ 

quick 

------------ 
```

If you want to remove any of these elements just take the corresponding files out of the right folder for the section you want to clear. You can't shorten these at all since the 'fill' of their middles are created by a single replicated (r) pixel so if you want to make sidebars slimmer than the lines or highlight bars you'll have to remove these elements to make them look better. 
That is why I have no lines or highlights used in my Etched Steel skin's sidebars. Their not being there doesn't hinder page navigation as the letters still turn from white to yellow when you put your mouse over them. That is 
enough of a visual clue to help you access the right screens, the highlights aren't necessary and the underlines are just a design element. 

## Scrollbars

The game's scrollbars are made up of three main pieces. The 'arrows', the 'slider' and the 'channel'. Each of these are made up of several pieces and are present in several different versions. They are all contained in the 'scrollbar' folder. 

The top/up arrow is 'less.png' while the bottom/down arrow is 'more.png' 
When the up arrow is clicked the game displays the 'less_clicked.png' version. 
When the up arrow is disabled, the game displays the 'less_disabled.png' version. In this case the 'less_over.png' and 'more_over.png' versions are just duplicates of the 'less.png' and 'more.png' files. Just an oddball thing I guess... 

The 'slider' as I've usually heard it referred to, is the bar that moves up and down when you click the arrows. It is made up of the 'thumb.png' variations. 
The variations are the same as the arrows, a standard set, a 'clicked' set, a 'disabled' set and an 'over' set. Each version is made up of three files. The 
'ends' of the default version are made up of 'thumb_top.png' and 'thumb_bot.png' and the area between is created by the replicated file 'thumb_mid.png'. I've 
marked off approximately how large the top and bottom files are with the white lines. 

The 'channel' the thumb travels is created by the three 'body' files. The 
'ends' of the default version are made up of 'body_top.png' and 'body_bot.png' and the area between is created by the replicated file 'body_mid.png'. It draws as the background between the two arrows. 

## Radio Buttons and Checkboxes

Under the scrollbar graphic is a clip from the 'Practice' screen to show your Radio Buttons and Checkboxes in action. These files, in 'on' and 'off' versions (displayed and not displayed) are found in their own folders. The rounded indicators are in the 'radio_button' folder and the checkmarks are found in the 'checkbox' folder. 

## Menus

At the top right of the screen is the are about menus. I've covered this one pretty well in the text of this screen but to summarize: 

The nine 'box' files create the backround color of your menu. 

Menu items that have a sub-menu are drawn with the arrows notations. The 
y are created by the 'item_right.png, item_left.png and item_mid.png' files. 

The divider lines between sections of the menu are drawn by adding the 'line' files to the top of the 'box' files. 

It's easiest to keep the 'item' files blank and keep the 'line' items transparent except for the very faint divider line. This way you don't have to worry about a striping look or managing the overlaying effects. 

The highlight color that indicates where you are in the menu is drawn by the 'item_over' files. 

Watch how transparent you make your menu colors, if there is too much of the backround showing through it can make you menus really hard to read. Along the same lines, make sure you check how your new menus look on all the different screens as they all have a different set of graphics underneath their menus. Some screens may be more distracting underneath your menus than others. 

## Buttons

There are two main button types and then the + / - / = button sets. Each are created via nine files. Eight create the frame and the mid.mid file replicates to fill in the center. 

Main Buttons: the main oval buttons are created from two different file sets. Both are found in the 'button' folder. The standard buttons, like those for cancel, ok, etc., are the button files in the button folder that aren't in an additional subfolder. 

The buttons with arrows are tied to dropdown menus. They are found in the dropdown subfolder of the 'button' folder. 

Each of these sets have clicked versions that give the button movement when you click it, a 'disabled' version for when they are not active, and an over version which &quot;lights&quot; the button when your mouse crosses it (in the same manner as the 'clicked' versions of the scrollbars).

Selection Buttons Another set of buttons are found in the 'selection' folder. These files create the + and - buttons pictured. They are used in contract offer screens and filter screens among others. 

Last up on the guide page in the bottom right of the screen is a clipping from the scouting report screen. The scouting stars displayed there, and later on the draft screen are also found in the 'icons' folder, in the 'scouting' subfolder. They are named '1star.png' through '5star.png.' I like to make the 5star.png file clearly different from 1 through 4 as 5star players are as good as you can get but that's just a personal design decision I think looks good; skins are all about what you think looks good though so just go for it!! 

# Page Two - Startup Screen

Before we move on to elements used on specific screens, let's use the startup screen as a starting point to discuss a couple of elements used on multiple screens we haven't covered yet: 

## Backgrounds

Two basic elements elements here. The background of the startup screen is named startup.png in the background folder. The other file in that folder draws the background for all your game screens. These are the only backrounds in [[EHM 2005]] unlike previously backrounds could be assigned to cetain screens. It's one screen fits all now... That file is named default.png. These have to be .png files.

## Titlepanels

The first of your three titlebar sets is used here. All three sets are found in the 'titlepanel' subfolder of the 'interface' folder. All three are created from a large 'left' piece and a large 'right' piece, connected by a replicating 'mid' file. If doing some kind of pattern on a titlebar it is that replicated 'mid' that will get you so you'll have to test out ways to make it look as good as possible. 

The set used on this screen is the 'special' set. It is separate because it doesn't need to work in with the sidebar like the titlepanel for use on the game screens does. 

The 'match' set is used to display the titlebars for th 
e boxscore/match view (as seen on page 4). They are a different size to accomodate the scoreboard display. 

Everything else is covered by your standard titlebars which are just named 'titlepanel_right.png' etc. 

Footer Since this version of the 'footer' graphic doesn't need to create the bottom portion of the sidebar it is drawn from different files. They are in the 'footer' subfolder of the 'interface' folder. The versions used here are named 'special_left.png' etc., we already covered the 'infopanel' versions that are used on the other game screens. 

Setup Icons The icons shown here are found in the 'setup' folder. They use four versions in the same manner as the game's other buttons. 

The .col file We started off talking about the .skn and .col files. I skipped the description of the .col files because the startup file guide page has that information. The example here is how to change a line in that file in order to display a different color behind the game title text here. You can also easily change the color of the text and the outline color for the text. I have figured out the vast majority of these options as well. I highly encourage you to look at my .col guide as well. That will help you both make your skin look more cohesive as well as being a way to match up the game's text with your new skin elements. To see just how much you can change check out my 'Whiteout' skin as that skin not only uses a heavily cutomized .col file but it also flips the game entirely to be light on dark instead of dark on light as the default skin does. Believe me when I say that was vastly easier to say than do!! 

It involves a lot of tweaking and testing of colors but it's worth ivesting the time because it will give your skin a truly custom look and feel. Enough on that though! 

On to our next screen: 

# Page Three: Roster and Tactics Screens

This is a splitscreen including a screen shot of the roster screen and the tactics screen. 

## Roster Screen

This screen has two sets of square buttons. 

The smaller versions that display in the 'Inf' column are used to designate a player being injured, on the IR, away with an international team and others. Each of these subsets are in the 'status' folder by color: blue, grey, orange, red and yellow. 

The larger buttons, red and blue in the default skin, are located in the 'button' folder. The red buttons, which display when a player is not selected, are in the 'unpicked' folder. The blue buttons, used when a player is dressed in your lineup, are located in the 'picked' folder. These buttons are also used on the tactics screen and on the jersey number selection screen and I've added more info about creating buttons that will work on your roster and on your jersey numbers selection screen too. 

## Tactics Screen

The black player icons here are located in the 'tactics' subfolder of your 'icons' folder. These work in the same manner as the larger versions used on player pages. We covered that on the first page. If you do create a custom set for the default player icons you can just scale them to this size for use here. Just leave aome extra space at the bottom of the image so it doesn't cut off the bottom of your image. 

The 'locked' and 'unlocked' icons used here are also located in the 'icons' folder. 

This version of the ice surface and boards is the 'tactics.png' file in the 'match' folder. 

# Page Four: The Match Screen

This is the screen that uses the 'match_' versions of your titlepanels, as noted here. 

## Scoreboard

This page details the pieces that make up the scoreboard image. These images are found in the 'scoreboard' subfolder or the 'match' folder. 

The blue background color is created by two large pieces: 'scoreboard_right.png' and 'scoreboard_left 
.png'. They are connected by the replicated 'scoreboard_mid.png' file. 

The two round lights are created by the 'powerplay.png' file. When there is a powerplay the 'powerplay_over.png' versions are displayed. 

I realize that the files being names that way may confuse people. Yes, the 'powerplay' lights display at all times except for when there is a powerplay. That's when the 'powerplay_over' files display. When the powerplay is over the 'powerplay_over' files turn off and go back to just displaying the 'powerplay' files. It's there to keep you on your toes.  

All of the 'boxes' here on the scoreboard are created by the 'timebox' files in the 'scoreboard' folder. 

When you click on the 'Ratings' option in the sidebar here, you'll see the graphics for 'Stars of the Game'. The first star gets the gold star, the second gets the silver and the third gets the bronze. These files are found in the 'icons' folder, named by color. When changing these check them in game to see how they are lining up; you may have to leave space at the bottom of your image to get the image to linesup between the lines correctly. 

## Rink and Goal

The 2005 rink display is created in three pieces. Here's their names and locations: 

The boards: match/rink_boards.png 
The rink markings: match/rink_markings.png 
The ice: match/rink_ice.png 

The 'ice' is now a graphic that overlays your rink markings file. If you wanted to make a rougher or darker ice surface you can edit that file but again test it in game to amke sure it looks okay. 

The goal file is found in the match folder and the colors that fill in behind the numbers for the shots displays are in the 'shot' subfolder of the 'match' folder. 

The orange text is a new addition explaining an odd quirk of the game's skin system that will affect the &quot;this player has the puck&quot; image on your game/boxscore views. 

# Page Five: The Dialog Screen

Pictured is the individual player orders dialog screen. The game will also display a dialog box when you are searching for players/staff for the setting of filters and others. 

The box format shouldn't throw you at this point, so I'll just mention they are the 'fore' files found in the 'dialog' folder. The 'back' set can be used to draw a color backdrop over the whole screen here (behind hte dialog box). If you wanted your dialog boxes to show up on a solid black background for example you'd make your 'back' files black. This page tends to be a bit buggy and they've tested various versions of layouts for this screen so some of this could be innacurate, you'll just have to test it and find out. 

The main reason I include this page is to display the new 'stealth' buttons. This button set is in the 'stealth' subfloder of the 'buttons' folder. 

When not selected all that displays is the circle with the downward arrow. That piece is 'stealth_right.png'. When you roll your cursor over one of the items you then get a button that pops up. Stealthy huh? The files responsible for this display are the 'stealth_over' files. They are named and have options just like all the other buttons we've gone over so I won't spell that out again. 

# Conclusion

Now that you know what all the pieces do and where they are stored you can fire up your image editor of choice and start creating your own custom versions and then upload them for us all to check out! 

If you have any questions feel free to hop over to the forums and ask 'em. Finish off your skin transformation journey with a run through the .col file guide and you'll know almost as much as I do about the game's graphic elements! Of course if you figure something new let me know and we can add it in. 

Happy skinnin', 

Minstrel
