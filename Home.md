# Welcome to the cera-lgn wiki!

I'll try to keep this updated with information on how to use and contribute to the bot. The stylized names of sub-projects are based on the long running [Invoker](https://scryfall.com/search?q=name%3A%2Finvoker%24%2F+-is%3Areprint&order=released&dir=asc&as=grid&unique=cards) mega-meta-cycle.

## Starlight

### Commands  
``/v2_pack`` has three fields. The first is the ``set``; you can type the name of the set you want, but be sure to **click the option** in order to select the set from which you want packs. Add a ``num`` to request that many packs, default 36, and/or select True in the ``lands`` option to include a pack of basic lands, default False.  
``/v3_pack`` is the same as ``/v2_pack``, but with a different list of sets.  
``/v3_p1p1`` loads a collage of card images from a pack of a set you choose. Good for testing or having a discussion on what card you'd take from the pack.  
``/v3_upload`` is a bit more complicated. Upload a finished ``V3`` set file, and it'll make packs from that file just like ``/v2_pack``. It does not permanently add that file to the catalogue of available sets.   

### Making a pack
The pack creation script opens a V2 or V3 json file and parses its contents. The file structure for V3 is explained on [this page](https://github.com/iammoonman/cera-lgn/wiki/Starlight-V3), and instructions for creating and contributing V3 files can be found on [this page](https://github.com/iammoonman/cera-lgn/wiki/Creating-a-V3-Set-File).   

## Glintwing

The drafthandler project was born from Discord's interactions system, featuring buttons and select menus. Its file formats are built with the companion website, Bloodrite, in mind. It uses pycord as a wrapper to interface with Discord's API.  

### Commands
Visit [this page](https://github.com/iammoonman/cera-lgn/wiki/Glintwing-Usage-Guide) for a more detailed look at using Glintwing.


## Flamewave

The Flamewave module handles importing data from external sources for use in the bot, as well as exporting data in various formats or to APIs.

### Commands

``/cc_cube`` generates packs from a cube on CubeCobra using the cube's Cube ID, usually visible in its link. For ``https://cubecobra.com/cube/overview/6kb``, the Cube ID is ``6kb``.  
``/cc_p1p1`` loads an image of a single pack from a cube from CubeCobra. It uses the default pack method, which can be changed on the CubeCobra page for the cube if you own it.  
``/dm_log`` takes in an draftmancer log file and returns a Tabletop Simulator save file with each player's cards separated out. Contact Moon for assistance.  
``/sc_search`` acts like the search bar from Scryfall and paginates the response.  

## Stonewood

The Stonewood folder contains files directly related to the Discord bot itself, including cogs for each other module.