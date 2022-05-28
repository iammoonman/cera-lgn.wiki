# V3 Set File Structure
The V3 structure has five root entries. The ``default_set``, ``full_name``, ``distros``, ``slots``, and the ``flag_data``.

## ```"default_set": "abc",```
This field identifies the set code for any entries in any sheet which are just a string. This saves some space.
## ```"full_name": "Alpha Beta Charlie",```
This field helps to identify the set by name. It's not used for anything currently.
## ```"distros": [```
A distro sets out the structure of the slots called to add cards to the pack. One of them is chosen from this list for each pack.
### ```{```
### ```"slots": [ { "c": 9, "u": 3, "r": 1, "f": 1 }, ]```
Each key calls that slot to add one of its options to the pack. The order of the keys matters for the ending order of the cards in the pack. The numbers in this field have no meaning other than to keep semantic track of how many cards should be in a pack.
### ```"drops": [ { "slot": "c", "key": "b", "count": 1 }, ]```
Each object in this list reduces the cards taken from given sheet in the given slot by 1.
### ```"freq": 1.0```
How often this distro is chosen, relative to others. To make it easy, make sure the sum of this field across all distros equals 1.
### ```},```
There can be as many or as few distros as necessary. Usually, a set will have one distro for a pack with no foils, and one for a pack with a foil.
## ```],```
## ```"slots": {```
A slot contains all the information to add cards to the pack, including how many cards are added when it is invoked.
### ```"c": {```
Each key should be unique.
#### ```"flags": [],```
Flags identify which slots use the flag data at the bottom of the file.  
The two active flags currently are ``foil`` and ``duplicate_control``.
#### ```"options": [ {"struct": {"a": 1, "b": 2}, "freq": 0.9}, ]```
An option identifies exactly how many cards from which of this slot's sheets are added to the pack.  
Keep things simple, and make sure these freq fields also sum to 1.
#### ```"sheets": { "a": [[ "1", "def" ],"2"], "b": [ ... ] }```
Sheets are lists of card data in either the form of a list, where the first entry is the collector number as a string and the second entry is the set code as a string, or just a string collector number. If it's a string, the set code is assumed to be the default set code from above.
### ```},```
```
"u": { ... }, 
"r": { ... }, 
"f": { "flags": [ "foil" ], ... }
```
There can be as many or as few slots as necessary, and they do not have to follow the names of these slots.
## ``` }, ```
## ```"flag_data": {```
### ```"duplicate_control": { "r": {"count": 60, "max_length": 1} },```
When the alg chooses cards, it will select ```"max_length"``` cards from a pre-generated set of numbers of range ```( 0 - 59 )```. This index is used to choose cards from the ```"r"``` slot's sheets as it adds cards to the pack. The indexes are chosen to prevent the same index from coming up more than once or twice when generating multiple packs at the same time.
### ```"sequenced": { ... }```
This flag is in development. It will provide ways to control the order of chosen options as they appear in a booster box.
## ```}```
# New sets
To add or edit a set in this project:
1. Open a pull request to this repo.
    - Use the set_template_3.json file and this wiki page as guides.
    - Check out this repo's [GitHub Pages site](https://iammoonman.github.io/cera/) for a GUI to visualize your sheets.
    - Put the new or edited file in the packcreator/sj3 folder.
    - Make no other changes to the repo.
2. In the PR, describe the following:
    - What set or part of a set you're editing or adding.
    - The sources for each individual sheet and any pack information, including yourself if you made some parts up.  
        - There is no problem with making stuff up in your custom set file, except in the case of files representing official Magic sets.
    - What makes your new set great, if you're making a new set.