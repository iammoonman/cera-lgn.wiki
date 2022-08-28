# V3 Set File Structure
The V3 Set file contains all the instructions needed to generate packs. By following this outline, your set file should look something like [this](https://github.com/iammoonman/cera/blob/main/packcreator/sj3/afr.json).  
## How The Bot Makes Packs
The bot makes a pack by reading sequences of card identifiers from the sheets that the file provides. Check out the two images below.  
The first image shows a pack of Adventures in the Forgotten Realms, with collector numbers overtop the art of the common cards.  
![PACK](https://cdn.discordapp.com/attachments/874299329412747324/1013538892634411029/pack.png)  
The second image is taken from the V3 file for Adventures in the Forgotten Realms. It shows the "c" slot. You can see that the highlighted numbers also show up in the pack.  
![SHEET](https://cdn.discordapp.com/attachments/874299329412747324/1013538892978323569/sheet.png)  
At the top of the file, the highlighted block contains some identifiers. There's a little bit of syntax there, but look for ``"a": 2``. Observe that the pack contains ``2`` cards from the sheet labelled ``"a"``, and similarly for ``"b"`` and ``"c"``. That information is contained within an ``"option"``, which has a weighted chance AKA ``"freq"`` of being chosen alongside the other two possible outlines for the slot.  

The uncommons and rares are outlined in the same way, just not shown in this example. Keep in mind that there is no special distinction between slots. The label is to help humans stay organized, since we know that ``"c"`` stands for common, ``"u"`` for uncommon, etc.  
*(For slots with few cards added to the pack, such as the rare slot, use the ``"duplicate_control"`` flag described further down this page.)*  

In summary,
1. We create a long list of card collector numbers.
1. Then, we identify how many cards to take from that list.
1. Finally, the bot takes some cards from the list and puts them into the output pack.  

## Root Structure
The V3 structure has five root entries. The ``default_set``, ``full_name``, ``distros``, ``slots``, and the ``flag_data``.

```
{
	"default_set": str, // Set Code
	"full_name": str, // Set Name
	"distros": Distro[], 
	"slots": {
		str: Slot
	},
	"flag_data": FlagData
}
```

## Distro Structure
A distro identifies the slots called to add cards to the pack. One of them is chosen from this list for each pack.

There can be as many or as few distros as necessary. Usually, a set will have one distro for a pack with no foils, and one for a pack with a foil.  

Keep in mind that the slot determines how many cards are added to the pack, not the number in the distro. The numbers here are for error checking.

```
{
	"slots": {
		str: int
	},
	"drops": {
		str: Drop[]
	},
	"freq": float
}
```
![AFR DISTROS](https://cdn.discordapp.com/attachments/874299329412747324/1013550550844981259/unknown.png)

### Slots
Each key calls that slot to add one of its options to the pack. The order of the keys matters for the ending order of the cards in the pack. The numbers in this field have no meaning other than for humans to keep track of how many cards should be in a pack.  
In the image above, Adventures in the Forgotten Realms takes cards from the ``"c"``, ``"u"``, and ``"r"`` slots, and 33% of the time also takes cards from the ``"f"`` slot.

### Drops
For each slot ``key`` in the outer drops object, it chooses one of the items in the list based on its ``freq``. Then, it subtracts ``count`` from the number of cards taken from the sheet with that ``key``.  
In the image above, Adventures in the Forgotten Realms has one potential drop to make room for the ``"f"`` slot's card. It will take one fewer card when choosing cards from the ``"c"`` slot's ``"b"`` sheet. The other distro does not have any drops.
```
[key: str]: [ {"key": str, "count": int, "freq": float} ]
```

### Freq
How often this distro is chosen, relative to others. To make it easy, make sure the sum of this field across all distros equals 1.

## Slot Structure
```
{
	"flags": str[],
	"options": [
		{ 
			"struct": {str: int}, 
			"freq": int 
		}
	],
	"sheets": {
		str: str[]
	}
},
```

### Flags
Flags identify which slots use the flag data at the bottom of the file.  

The two currently available `flag` strings are ``"foil"`` and ``"duplicate_control"``.

### Options
An option identifies exactly how many cards from which of this slot's sheets are added to the pack. Make sure these freq fields sum to 1.

### Sheets
Sheets are lists of card data in either the form of a list, where the first entry is the collector number as a string and the second entry is the set code as a string, or just a string collector number. If it's a string, the set code is assumed to be the default set code from above.

## FlagData
```
{
	"duplicate_control": {
		"slots_counts": { 
			str: {
				"per_pack_count": int, "max_sheet_length": int
			} 
		}
	},
	"sequenced": {
		str: str[]
	}
}
```

### Duplicate Control

When the alg chooses cards, it will select ```per_pack_count``` cards from a pre-generated set of numbers of range ```( 0 - max_sheet_length )```. This index is used to choose cards from the ```"r"``` slot's sheets as it adds cards to the pack. The indexes are chosen to prevent the same index from coming up more than once or twice when generating multiple packs at the same time.

### Sequenced

This flag is in development. It will provide ways to control the order of chosen options as they appear in a booster box.

# New sets

To add or edit a set in this project:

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