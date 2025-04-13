# Welcome to the PF2e Alchemist Remaster Duct tape wiki!

> [!IMPORTANT]
> PF2e system has been updated with the Player Core 2 Alchemist features. This module still functions and provides added functionality and quality of life features aimed to streamline playing Alchemist.

This module was originally created to be a hot-fix for some Remaster Alchemist functionality, mainly Quick Alchemy (using versatile vials to craft infused alchemical items rather than reagents), in Foundry until the official update was released. It has grown from suggestions of the community and now it has more features. 

[Explaining Quick Alchemy, Versatile Vials,-Quick Vials, Field Vials, etc.](https://github.com/thejoester/pf2e-alchemist-remaster-ducttape/wiki/Explaining-Quick-Alchemy,-Versatile-Vials,-%22Quick-Vials%22,-%22Field-Vials%22-etc)

## Supported Features

The following Alchemist features are covered by this module:

### [Quick Alchemy](https://github.com/thejoester/pf2e-alchemist-remaster-ducttape/wiki/Quick-Alchemy)
A Macro is included in the Module compendium that will walk player through crafting items using Quick Alchemy.

### Versatile Vials
Support for finding versatile vials while exploring, will detect in game time changes and prompt in chat to add vials.

### Quick Vials / Field Vials
Part of the Quick Alchemy feature, this module assists with crafting Quick Vial bombs and Field Vials from research fields. 

### Research fields
The module has support for the following Research Field features: 
* [Bomber](https://2e.aonprd.com/ResearchFields.aspx?ID=5)
  * 🔴 **Field Benefit** - not needed
  * 🟢 **Field Vial feature** - will prompt for damage type when crafting quick vial
  * 🔴 **Field Discovery** - not needed
  * 🟢 **Advanced Vials** - will prompt for special material when crafting a quick vial
  * 🔴 **Greater Field Discovery** - not needed
* [Chirurgeon](https://2e.aonprd.com/ResearchFields.aspx?ID=6)
  * 🔴 **Field Benefit** - not needed
  * 🔴 **Field Discovery** - not needed
  * 🟢 **Field Vial feature** - will prompt to craft healing vial when crafting quick vial
  * 🟡 **Advanced Vials** - Not yet implemented
  * 🟡 **Greater Field Discovery** - Not yet implemented
* [Toxicologist](https://2e.aonprd.com/ResearchFields.aspx?ID=8)
  * 🟢 **Field Benefit** - Will be prompted to create and apply injury poison, then which weapon to apply to, and then to attack
  * 🔴 **Field Discovery** - not needed
  * 🟢 **Field Vial feature** - Will check target resitance, immunity, and weakness to determine best damage type and apply it, defaults to poison
  * 🟢 **Advanced Vials** - Adds persistent damage to vial
  * 🔴 **Greater Field Discovery** - Not needed
* [Mutagenist](https://2e.aonprd.com/ResearchFields.aspx?ID=7)
  * 🔴 **Field Benefit** - Handled by the system
  * 🔴 **Field Discovery** - Not needed
  * 🟢 **Field Vial feature** - Handled by the system
  * 🟡 **Advanced Vials** - Implemented
  * 🟡 **Greater Field Discovery** - Not yet implemented

***

This module implements features using the following "sub-modules":

* [Quick Alchemy](https://github.com/thejoester/pf2e-alchemist-remaster-ducttape/wiki/Quick-Alchemy) - Macro tool to craft infused alchemical items using versatile vials. Support for Double Brew feat. 

* [Alchemist Feats](https://github.com/thejoester/pf2e-alchemist-remaster-ducttape/wiki/Powerful-Alchemy)
  * [**Powerful Alchemy**](https://2e.aonprd.com/Classes.aspx?ID=56) - Will monitor crafted infused items, and if relevant will update the item description, including inline checks to use the Alchemist Class DC for saves if the character has the Powerful Alchemy feat. 
  * [**Double Brew**](https://2e.aonprd.com/Classes.aspx?ID=56) - Quick Alchemy macro will prompt to make an additional item using Double Brew.
  * [**Debilitating **Bomb](https://2e.aonprd.com/Feats.aspx?ID=5778) -  Will monitor crafted infused items, and if relevant will update the item description to include debilitating bomb description and saving throw link. 

* [Vial Search](https://github.com/thejoester/pf2e-alchemist-remaster-ducttape/wiki/Vial-Search) - Will monitor game world time, when 10 minutes or more pass will prompt in chat to "find" versatile vials and add to inventory. Supports Alchemical Expertise feat. 

* [Level Up](https://github.com/thejoester/pf2e-alchemist-remaster-ducttape/wiki/Level-Up) - Will monitor when alchemist levels up, and add higher level versions of known formulas. For example if character knows Elixir of Life (Minor), when you reach level 5 it adds Elixir of Life (Lesser) formula.

* [Formula Search](https://github.com/thejoester/pf2e-alchemist-remaster-ducttape/wiki/Formula-Search) - Adds a search bar to the crafting tab for formulas to filter formulas. 
