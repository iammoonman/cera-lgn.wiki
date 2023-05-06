# Welcome to the cera wiki!

I'll try to keep this updated with information on how to use and contribute to the bot. Each cera project has two names, one to identify its main file and stylized name, and another to spell out its purpose and folder title. The stylized names are based on the long running [Invoker](https://scryfall.com/search?q=name%3A%2Finvoker%24%2F+-is%3Areprint&order=released&dir=asc&as=grid&unique=cards) mega-meta-cycle.

## Starlight / packcreator

### Commands  
``/v2_pack`` has three fields. The first is the ``set``; you can type the name of the set you want, but be sure to **click the option** in order to select the set from which you want packs. You can send the command now, or add a ``num``ber of packs, default 36, and select True in the ``lands`` option to get a lands pack included.  
``/v3_pack`` is the same as ``/v2_pack``, but with a different array of options.  
``/v3_p1p1`` loads a large image of all the cards in a set you choose, similar to ``/v2_pack``. Good for testing or having a discussion on what card you'd take from the pack.  
``/v3_upload`` is a bit more complicated. Upload a finished ``V3`` set file, and it'll make packs from that file just like ``/v2_pack``. It does not permanently add that file to the catalogue of available sets.   

### Making a pack
The pack creation script opens a V2 or V3 json file and parses its contents. The file structure for V3 is explained on [this page](https://github.com/iammoonman/cera/wiki/Starlight-V3), and instructions for creating and contributing V3 files can be found on [this page](https://github.com/iammoonman/cera/wiki/Creating-a-V3-Set-File).   

## Glintwing / drafthandler

The drafthandler project was born from Discord's interactions system, featuring buttons and select menus. Its file formats are built with the [companion website](http://the-rat-zone.xyz) in mind. It uses pycord as a wrapper to interface with Discord's API.  

### Commands
Visit [this page](https://github.com/iammoonman/cera/wiki/Glintwing-Usage-Guide) for a more detailed look at using Glintwing.

## Smokespew / cardgetter

The cardgetter project is inspired by the Scryfall Discord bot, but aims to be more extensible, flexible, and descriptive, as well as expand its data sources beyond just cards and the Scryfall API.

### Commands

``/sc_search`` acts like the search bar from Scryfall and paginates the response.  
``/sw_card`` puts a card display on the website, and has four required fields. ``title`` is not the name of the card, and instead refers to the title of the display. You may display several copies of a card with different titles to distinguish them. ``set`` and ``cn`` are for the set code and collector number of the card to display, and should be exact. Finally, ``description`` is a text blurb that will appear as a tooltip on the display.

## Flamewave / webimporter

The webimporter project contains the ways that CERA interacts with external web projects such as CubeCobra or MTGADraft.tk. CERA is not affiliated or endorsed by any of those projects.

### Commands

``/cc_cube`` generates packs from a cube on CubeCobra using the cube's Cube ID, usually visible in its link. For ``https://cubecobra.com/cube/overview/6kb``, the Cube ID is ``6kb``.  
``/cc_p1p1`` is just like ``/v3_p1p1``, but based on a cube from CubeCobra.
``/tk_log`` takes in an mtgadraft.tk log file and returns a Tabletop Simulator save file with each player's cards separated out. Contact Moon for assistance. 

## Stonewood / pagessite

The pagessite refers to a Svelte project which compiles to the statically hosted GitHub Pages site for the CERA repository. It displays event and player statistics, as well as host web based tools for the other projects in this repo.  

## Dawnglare / draftscript

This project contains scripts and objects related to the [drafting script](https://steamcommunity.com/sharedfiles/filedetails/?id=2903612377).  

## Frostwind / ttpencoder  
  
This project will be a Tabletop Playground version of Tipsy Hobbit & Amuzet's encoder module from Tabletop Simulator, with as much feature parity as possible. It may also include additional features, given the different structure of Tabletop Playground modules.