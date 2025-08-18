# Settings for P2Fe Alchemist Remaster Duct Tape

Here is the breakdown of the settings and what they do. 

<img width="1098" height="1266" alt="image" src="https://github.com/user-attachments/assets/eea7f235-957c-451d-9f7f-4ddb29fb8493" />

## Add compendiums
[Add Homebrew compendiums](https://github.com/thejoester/pf2e-alchemist-remaster-ducttape/wiki/Adding-homebrew-compendiums) for the module to use so any home-brew items will be included in this module's features. 

## Quick Alchemy: Show description panel
Show description of item in Quick alchemy dialog when selecting item to craft. 

## Quick Alchemy: remove temporary items at start of turn
If you want infused items created by the Quick Alchemy macro to be removed at the start of the alchemist's turn.

## Quick Alchemy: remove temporary items at end of combat?
If you want infused items created by the Quick Alchemy macro to be removed at the end of combat.

## Quick Alchemy: Send chat message when removing temp quick alchemy items
If you want to show a message in chat log when temp items are removed. 

## Quick Alchemy: Send all crafted items to chat
If you want items made with Quick Alchemy macro to add a chat card for the item. 

## Quick Alchemy: Enable size-based alchemy?
If you want to adjust the size of items created by Quick Alchemy macro based on the size of the Alchemist character. This allows Tiny creatures to be able to use Quick Alchemy. 
Available options:

* Disabled - will disable this tool.
* Tiny only (default) - will only resize crafted items for tiny sized characters.
* All Sizes - will also make larger items for larger characters.

## Enable Powerful Alchemy
Enabled the module to adjust DC of created items for alchemists with the [Powerful Alchemy feat](https://2e.aonprd.com/Classes.aspx?ID=56).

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

## Level Up: Prompt setting for lower level formulas
How to prompt when removing lower level formulas when you know the higher level version. 
Available options:
* Disabled - do not remove formulas on level up.
* Ask for all (default) - will ask once for all formulas being removed.
* Ask for each - will ask for each formula individually.
* Auto - will automatically remove formulas without asking. 

## Level Up: Permission to add/remove formulas to actor
Sets default of who is asked to add/remove formulas upon level up. If no owner of the character is logged in, GM will be prompted. 
Available Options:
* GM - Will ask the GM if formulas will be added on level up.
* Owner - Will ask character owner if formulas will be added on level up. 

## Level Up: Add list of new formulas added upon level up to chat
Enable / disable sending a message to chat with list of added/removed formulas to chat on level up. 

## **Vial Search Reminder**
Enable / disable to prompt character to add versatile vials when at least 10 minutes pass.

## Display when alchemist has max vials already
If you want to show even if alchemist is at max vials

## **Enable Formula Search**
Enable / disable search bar on crafting tab to search formulas

## Collapse item description in chat
Shortens chat messages with long item descriptions, click the Eye icon to expand.
**Note!:** This setting will auto disable if you have the [PF2e Workbench module](https://foundryvtt.com/packages/xdy-pf2e-workbench) collapse setting enabled. 

## Show Quick Alchemy Help Button
Shows help button on the Quick Alchemy macro

## **Debug Level**
Set the level of messages shown in console for debugging. It is recommended that unless submitting a bug report or troubleshooting to leave this set to "None" or "Errors" for performance reasons. 
Available Options:
* None - disables all logging, 
* Errors - shows only errors. 
* Warnings - includes warnings and errors. 
* All - includes all info, warnings, and errors.
