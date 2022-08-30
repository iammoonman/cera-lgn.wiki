# Welcome to the cera wiki!

I'll try to keep this updated with information on how to use and contribute to the bot. Each cera project has two names, one to identify its main file and stylized name, and another to spell out its purpose and folder title. The stylized names are based on the long running [Invoker](https://scryfall.com/search?q=name%3A%2Finvoker%24%2F+-is%3Areprint&order=released&dir=asc&as=grid&unique=cards) mega-meta-cycle.

## Starlight / packcreator

The packcreator project is cera's inception. I wanted to create a faster and more efficient way of generating packs for The Rat Zone's drafts, and it was a good excuse to keep my python skills fresh.  

### Making a pack
The pack creation script opens a V2 or V3 json file and parses its contents. The file structure for V3 is explained on [this page](https://github.com/iammoonman/cera/wiki/Starlight-V3), and instructions for creating and contributing V3 files can be found on [this page](https://github.com/iammoonman/cera/wiki/Creating-a-V3-Set-File).  
Think of a slot like a few buckets of cards, with a label slapped on. The bot looks at the first part of the file to see which buckets to take, then looks at that bucket's label to see how to take cards from it. It takes some cards from each bucket, and that adds up to create a pack.  
The distinction between V2 and V3 is almost invisible to the end packs, but are separated for convenience's sake.

### V2

The first version of the pack generation algorithm was clunky and unmanageable, so V2 is the real first version. The V2 structure implies a lot about the structure of Magic packs, most importantly that all the cards in the pack are from the same set. This caused a problem when Strixhaven: School of Mages was released, leading to plans for V3.  
Sets with files under this umbrella are contained in packcreator/setjson. I'd rather not make any more of these, now that V3 is ready.

### V3

In V3, most fields are explicitly named to prevent confusion and help human readability, expanding greatly on V2. V3 supports individual and generalized set fields, an aggressive duplicate rare prevention system, and pushes the generalizations for each sheet to their limits.  
Another goal with V3 is building more tools around the format, including a P1P1 image display and GUI forms to build the files rather than just by typing.  
Sets with files under this umbrella are contained in packcreator/sj3.

### Why not just choose cards randomly from the set?  

First of all, real packs don't work that way. Print sheets are used to balance packs around colors and power levels. All packs always contain all five colors, at least one creature, etc. There are some other fine-tuned controls that real packs use, but we probably won't go that deep. Using print sheet to choose cards makes the resulting packs reliable and balanced.  

Secondly, some packs have structural restrictions, such as Dominaria (2018) containing at least one Legendary permanent in each pack. This is far more difficult to achieve randomly.  

## Glintwing / drafthandler

The drafthandler project was born from Discord's interactions system, featuring buttons and select menus. Its file formats are built with the [companion website](http://the-rat-zone.xyz) in mind. This project uses pycord as a wrapper to interface with Discord's API.

### draft_class

The draft class is a controlled Swiss system, where winners play winners and losers play losers for N rounds.

### tourney_class

The tourney class is a single or double elimination seeded tournament bracket.

## Smokespew / cardgetter

The cardgetter project is inspired by the Scryfall Discord bot, and aims to be more extensible, flexible, and descriptive, as well as extend its data sources beyond just cards.

## Flamewave / webimporter

The webimporter project contains the ways that CERA interacts with external web projects such as CubeCobra or MTGADraft.tk. CERA is not affiliated or endorsed by any of those projects.

## Stonewood / pagessite

The pagessite refers to a Svelte project which compiles to the statically hosted GitHub Pages site for the CERA repository. It will replace the-rat-zone.click as a way to display event and player statistics, as well as host web based tools for the other projects in this repo.

## Future features