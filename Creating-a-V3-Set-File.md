# Creating a V3 Set File

There are a few ways to make a new set file.  
1. Most official sets follow a similar skeleton, so take a file from the [sj3 folder](https://github.com/iammoonman/cera/tree/main/packcreator/sj3) and just replace the print sheets with the cards from your set.
1. Grab the [v3 template file](https://github.com/iammoonman/cera/blob/main/packcreator/set_template.json) and edit the structure as you please, then fill the print sheets.
1. Build out the structure using this repo's [GitHub Pages site](https://iammoonman.github.io/cera/).

Whichever method you choose, save the result as a ``xxx.json`` file, where the ``xxx`` is a unique set code for your set. JSON files are particular about formatting, so use an online checker or just try opening the file in a web browser to find any syntax errors. Note that this won't solve any issues with the particulars of the V3 format.  

Once your file is ready, use the ``/v3_upload`` command in the Discord server and upload your file. The bot will attempt to create packs based on that file, and try to return information if there are errors. Each time you use the command, you'll have to upload your file again; the bot won't save it for you. 

If that doesn't throw any errors, open the returned file in Tabletop Simulator and carefully check the packs for structural problems. 

Finally, submit the completed V3 file to Moon via DMs or through the instructions at the bottom of this wiki page.

## Recreating an official set
This is a long and tedious process of analysis and careful design. If you're brave enough, take a look at the [set status](https://github.com/iammoonman/cera/wiki/Starlight-Set-Status) page on the wiki to see what sets aren't done yet, and pick your favorite. Let Moon know what set you're doing so that he can update the wiki page, or see if you can't work together with someone.   

The structure of an official set normally stays the same and can be copied from previous sets with minimal changes. More complicated requirements can usually be achieved with clever manipulation of slot options. For example, recreating Dominaria's legendary slot involved combining the rare and uncommon print sheets into one slot.  

Print sheet information is available in two ways; shown on the internet in forums or on [The Collation Project](https://www.lethe.xyz/mtg/collation/), or derived from pack openings.  

On any of The Collation Project's pages, you'll see this chart. Most of the time, each of those sections, the commons, rare, and uncommons, will be one ``slot`` each in the V3 file. The anatomy also shows the ``distro``s that can appear in the pack, generally whether or not the pack has a foil card. Further down, it may or may not also show the specific ``struct``s for the appearance of common or uncommon cards from their respective sheets.  
![anatomy](https://cdn.discordapp.com/attachments/874299329412747324/1019379198705553509/unknown.png)  
![sheet](https://cdn.discordapp.com/attachments/874299329412747324/1019379199057866895/unknown.png)  
Recreate the anatomy in the V3 file. Here's a partial example, showing how the sheets and makeup of the common slot translate from The Collation Project into the GitHub Pages site.  
![site](https://cdn.discordapp.com/attachments/874299329412747324/1019381885035630632/unknown.png)

If you're going to derive sheet structure from pack openings, get ready to type a lot.
1. Transcribe booster pack openings of your set. In a Google Sheets or Excel spreadsheet, mark down exactly what cards appeared where in the pack, in the exact same order. Most packs show commons first, then uncommons, then rares. Whether you go forward or backward, keep it consistent. Also keep track of your sources so you don't do the same one twice.
1. Take a good look at the packs and find consecutive sequences of cards. These sequences will repeat in roughly the same location in each pack.
1. Combine the data to form complete sequences, which will be that print sheet. Keep in mind that print sheets often contain more than one copy of the same card, but sheets are mutually exclusive.
1. Take those print sheets and convert them to collector numbers and put them into your V3 file in exactly that order.

Reconstructing the common sheets may require transcribing as many as 60 packs. Doing the same for uncommons could take as many as 100. Reconstructing the rare sheet is nigh impossible, and don't bother doing the foil sheets. For rares and foils, shuffle all of that rarity cards into their own sheets and control for rarity in that slot.  

If you cannot recreate the sheet reliably, just randomize it as best as you can. Note that same-colored cards of the same rarity don't sit next to each other in the sheet, and we can ensure that using the GitHub Pages site by dragging and dropping the cards into a better order.  ![URZAS LEGACY](https://cdn.discordapp.com/attachments/874299329412747324/1015284788623585350/unknown.png)

# Contributing

To add or edit a set in this project, you can DM me your set file on Discord, or:

1. Open a pull request to this repo.
    - Use the name ``starlight/<set_code>``, replacing ``<set_code>`` with an acronym for the set.
        - When making a custom set, be sure that the code doesn't overlap with another set and is future proof against official sets.

    - Use the set_template_3.json file and this wiki page as guides.

    - Check out this repo's [GitHub Pages site](https://iammoonman.github.io/cera/) for a GUI to visualize your sheets.

    - Put the new or edited file in the packcreator/sj3 folder.

    - Make no other changes to the repo.

2. In the PR, describe the following:

    - What set or part of a set you're editing or adding.

    - The sources for each individual sheet and any pack information, including yourself if you made some parts up.  

        - There is no problem with making stuff up in your custom set file, except in the case of files representing official Magic sets.

    - What makes your new set great, if you're making a new set.  

Check out other branches for examples of formatting and set file construction.