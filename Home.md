# Welcome to the PF2e Alchemist Remaster Duct tape wiki!

> [!IMPORTANT]
> PF2e system has been updated with the Player Core 2 Alchemist features. This module still functions and provides added functionality and quality of life features aimed to streamline playing Alchemist.

This module was originally created to be a hot-fix for some Remaster Alchemist functionality, mainly Quick Alchemy (using versatile vials to craft infused alchemical items rather than reagents), in Foundry until the official update was released. It has grown from suggestions of the community and now it has more features. 

[Explaining Quick Alchemy, Versatile Vials, "Quick Vials", "Field Vials", etc.](https://github.com/thejoester/pf2e-alchemist-remaster-ducttape/wiki/Explaining-Quick-Alchemy,-Versatile-Vials,-%22Quick-Vials%22,-%22Field-Vials%22-etc)

## Supported Features

This module implements features using the following "sub-modules":

* [Quick Alchemy](https://github.com/thejoester/pf2e-alchemist-remaster-ducttape/wiki/Quick-Alchemy) – Macro tool to craft infused alchemical items using versatile vials. Support for Double Brew feat and expanded functionality for Field Vials and Healing Bombs.

* **Alchemist Feats**
  * [Powerful Alchemy**](https://2e.aonprd.com/Classes.aspx?ID=56) – Will monitor crafted infused items, and if relevant will update the item description, including inline checks to use the Alchemist Class DC for saves if the character has the Powerful Alchemy feat.
  * [Double Brew](https://2e.aonprd.com/Classes.aspx?ID=56) – Quick Alchemy macro will prompt to make an additional item using Double Brew.
  * [Healing Bombs](https://github.com/thejoester/pf2e-alchemist-remaster-ducttape/wiki/Healing-Bombs) – Healing bombs are now fully supported. When using a Quick Vial for a healing item, the module creates a ranged Strike with proper tags (Alchemical, Consumable, Healing, Splash). Includes support for Greater Field Discovery: Chirurgeon (Automatically applies maximum healing). Splash Healing support.
  * [Munition Machinist Feat](https://2e.aonprd.com/Feats.aspx?ID=3172) (Gunslinger)
  * [Firework Technician Dedication](https://2e.aonprd.com/Archetypes.aspx?ID=119) - Note: Currently no way to limit crafting to 'firework' items, so will show all formulas.
  * [Wandering Chef Dedication](https://2e.aonprd.com/Feats.aspx?ID=7053) - When running Quick Alchemy macro will just open dialog to select food to create from formulas.
  * [Unstable Concoction](https://2e.aonprd.com/Feats.aspx?ID=5790) - When running Quick Alchemy macro, will prompt to make unstable concoction. 
  * [Improbable Elixirs](https://2e.aonprd.com/Feats.aspx?ID=5800) - When crafting magical consumables will remove magical trait, and add Elixir. When made with Quick Alchemy, makes it infused.
* [Vial Search](https://github.com/thejoester/pf2e-alchemist-remaster-ducttape/wiki/Vial-Search) – Will monitor game world time. When 10 minutes or more pass, it will prompt in chat to "find" versatile vials and add them to inventory. Supports Alchemical Expertise feat.

* [Level Up](https://github.com/thejoester/pf2e-alchemist-remaster-ducttape/wiki/Level-Up) – Monitors when an Alchemist levels up, and adds higher-level versions of known formulas. For example, if a character knows Elixir of Life (Minor), when they reach level 5 it adds Elixir of Life (Lesser) formula.

* [Formula Search](https://github.com/thejoester/pf2e-alchemist-remaster-ducttape/wiki/Formula-Search) – Adds a search bar to the crafting tab for formulas to help filter and locate known recipes.

* **Localization** – All chat messages, settings, tooltips, and labels are localized. Currently supports English (en), Polish (pl), and Brazilian Portuguese (pt-BR). Community translations are welcome!

* **Homebrew Alchemical Support** – The module now better supports custom homebrew alchemical items, including healing bombs and poison vials, as long as they use standard PF2E item flags and system fields.

### Quick Vials / Field Vials

Part of the Quick Alchemy feature, this module assists with crafting Quick Vial bombs and Field Vials from research fields. Logic is based on feats and active research fields, and prompts dynamically based on context.

### Research Fields

The module has support for the following Research Field features:

* [Bomber](https://2e.aonprd.com/ResearchFields.aspx?ID=5)
  * 🔴 **Field Benefit** – not needed
  * 🟢 **Field Vial feature** – prompts for damage type when crafting quick vial
  * 🔴 **Field Discovery** – not needed
  * 🟢 **Advanced Vials** – prompts for special material (e.g. silver, cold iron) when crafting
  * 🔴 **Greater Field Discovery** – not needed

* [Chirurgeon](https://2e.aonprd.com/ResearchFields.aspx?ID=6)
  * 🔴 **Field Benefit** – not needed
  * 🔴 **Field Discovery** – not needed
  * 🟢 **Field Vial feature** – prompts to craft a healing vial during quick alchemy
  * 🟡 **Advanced Vials** – Not yet implemented
  * 🟢 **Greater Field Discovery** – Not yet implemented (max healing via Greater FD is supported only in Healing Bombs)

* [Toxicologist](https://2e.aonprd.com/ResearchFields.aspx?ID=8)
  * 🟢 **Field Benefit** – prompts to create/apply injury poison Quick Vial and select weapon
  * 🔴 **Field Discovery** – not needed
  * 🟢 **Field Vial feature** – checks target resistance/immunity/weakness and selects damage type, defaults to poison
  * 🟢 **Advanced Vials** – adds persistent damage
  * 🔴 **Greater Field Discovery** – not needed

* [Mutagenist](https://2e.aonprd.com/ResearchFields.aspx?ID=7)
  * 🟢 **Field Benefit** – `Mutagenist field vial` macro in compendium
  * 🔴 **Field Discovery** – not needed
  * 🟢 **Field Vial feature** – handled by the system by toggling off penalties on roll window ([see #94](https://github.com/thejoester/pf2e-alchemist-remaster-ducttape/issues/94))
  * 🟢 **Advanced Vials** – implemented
  * 🔴 **Greater Field Discovery** – not needed

***

> Have suggestions or issues? [Open a GitHub issue](https://github.com/thejoester/pf2e-alchemist-remaster-ducttape/issues) or contribute to the wiki!

