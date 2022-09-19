# Welcome to the cera wiki!

I'll try to keep this updated with information on how to use and contribute to the bot. Each cera project has two names, one to identify its main file and stylized name, and another to spell out its purpose and folder title. The stylized names are based on the long running [Invoker](https://scryfall.com/search?q=name%3A%2Finvoker%24%2F+-is%3Areprint&order=released&dir=asc&as=grid&unique=cards) mega-meta-cycle.

## Starlight / packcreator

### Making a pack
The pack creation script opens a V2 or V3 json file and parses its contents. The file structure for V3 is explained on [this page](https://github.com/iammoonman/cera/wiki/Starlight-V3), and instructions for creating and contributing V3 files can be found on [this page](https://github.com/iammoonman/cera/wiki/Creating-a-V3-Set-File).   

## Glintwing / drafthandler

The drafthandler project was born from Discord's interactions system, featuring buttons and select menus. Its file formats are built with the [companion website](http://the-rat-zone.xyz) in mind. It uses pycord as a wrapper to interface with Discord's API.

## Smokespew / cardgetter

The cardgetter project is inspired by the Scryfall Discord bot, but aims to be more extensible, flexible, and descriptive, as well as expand its data sources beyond just cards and the Scryfall API.

## Flamewave / webimporter

The webimporter project contains the ways that CERA interacts with external web projects such as CubeCobra or MTGADraft.tk. CERA is not affiliated or endorsed by any of those projects.

## Stonewood / pagessite

The pagessite refers to a Svelte project which compiles to the statically hosted GitHub Pages site for the CERA repository. It will replace the-rat-zone.click as a way to display event and player statistics, as well as host web based tools for the other projects in this repo.