# Settings for P2Fe Alchemist Remaster Duct Tape

Here is the breakdown of the settings and what they do. 

![image](https://github.com/user-attachments/assets/94a0330e-9470-4fb8-9a12-e6cfe1467dd3)

## **Quick alchemy: Show formula Counts:** 
Will add a number to each drop-down on the Quick Alchemy tool that shows the counts of how many formulas there are. 

## **Enable size-based alchemy for Quick Alchemy:** 
(Optional) Will modify the size of items created by Quick Alchemy based on the size of the Alchemist character. This is mainly for tiny characters as tiny characters would be immediately encumbered by regular size items. 

Available options:

* Disabled - will disable this tool.
* Tiny only (default) - will only resize crafted items for tiny sized characters.
* All Sizes - will also make larger items for larger characters.

## **Enable Powerful Alchemy**
Will enable / disable this feature. 

## **Level Up: Add higher Level versions of known formulas upon level up**
Available options:
* Disabled - do not add formulas on level up.
* Ask for all (default) - will ask once for all formulas being added.
* Ask for each - will ask for each formula individually.
* Auto - will automatically add new formulas without asking. 

## **Level Up: Lower level formula handling**
This option determines how lower level formulas are handled upon level up. How it asks you is handled the same as the setting for adding higher level versions (Ask for all, Ask for each, Auto). 
Available options:
* Disabled - do not add/remove lower level formulas on level up.
* Add lower level formulas - Will add lower level versions of known formulas if not already known. 
* Remove lower level versions- Will remove a formula if a higher level version is known / learned to keep your formula list clean. This option is default and recommended to help Foundry performance. 

## **Level Up: Permission to add/remove formulas to actor**
Sets default of who is asked to add/remove formulas upon level up. If no owner of the character is logged in, GM will be prompted. 
Available Options:
* GM - Will ask the GM if formulas will be added on level up.
* Owner - Will ask character owner if formulas will be added on level up. 

## **Level Up: Add list of new formulas added upon level up to chat**
Enable / disable sending a message to chat with list of added/removed formulas to chat on level up. 

## **Vial Search Reminder**
Enable / disable to prompt character to add versatile vials when at least 10 minutes pass.

## **Enable Formula Search**
Enable / disable search bar on crafting tab to search formulas

## **Debugging Level**
Set the level of messages shown in console for debugging. It is recommended that unless submitting a bug report or troubleshooting to leave this set to "None" for performance reasons. 
Available Options:
None disables all logging, 
All - includes all info, warnings, and errors.
Warnings - includes warnings and errors. 
Errors - shows only errors. 