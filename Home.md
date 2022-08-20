# Welcome to the cera wiki!

I'll try to keep this updated with information on how to use and contribute to the bot. Each cera project has two names, one to identify its main file and stylized name, and another to spell out its purpose and folder title. The stylized names are based on the long running [Invoker](https://scryfall.com/search?q=name%3A%2Finvoker%24%2F+-is%3Areprint&order=released&dir=asc&as=grid&unique=cards) mega-meta-cycle.

## Starlight / packcreator

The packcreator project is cera's inception. I wanted to create a faster and more efficient way of generating packs for The Rat Zone's drafts, and it was a good excuse to keep my python skills fresh.  

### Making a pack
The pack creation script opens a V2 or V3 json file and parses its contents. The file structures are explained in the respective wiki pages. Then, it takes a given number of cards from each given sheet to create the pack. Cards are denoted as their collector number and set code, for example ``[ "1", "afr" ]`` is ``+2 Mace`` from Adventures in the Forgotten Realms.  
Think of a slot like a few buckets of cards. The bot looks at the first part of the file to see which buckets to take, then looks at that bucket's label to see how to take cards from it.  
The distinction between V2 and V3 is almost invisible to the end packs, but are separated for convenience's sake.

### V2

The first version of the pack generation algorithm was clunky and unmanageable, so V2 is the real first version. The V2 structure implies a lot about the structure of Magic packs, most importantly that all the cards in the pack are from the same set. This caused a problem when Strixhaven: School of Mages was released, leading to plans for V3.  
Sets with files under this umbrella are contained in packcreator/setjson. I'd rather not make any more of these, now that V3 is ready.

### V3

In V3, most fields are explicitly named to prevent confusion and help human readability, expanding greatly on V2. V3 supports individual and generalized set fields, an aggressive duplicate rare prevention system, and pushes the generalizations for each sheet to their limits.  
Another goal with V3 is building more tools around the format, including a P1P1 image display and GUI forms to build the files rather than just by typing.  
Sets with files under this umbrella are contained in packcreator/sj3.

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