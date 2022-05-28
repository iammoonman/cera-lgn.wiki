# V3 Set File Structure

```
{
    "default_set": "abc",                       <---    // Default set code,
                                                        // listed to save space.
    "full_name": "Alpha Beta Charlie",          <---    // The full name of the set.
                                                        // Used by the bot to display
                                                        // autocomplete options.
    "distros": [
        {
            "slots": { "c": 9, "u": 3, "r": 1, "f": 1 },// Identifies which slots and
                                                        // how many cards from that slot
                                                        // will be taken.
            "drops": [
                { "slot": "c", "key": "b", "count": 1 } // Identifies the slot and sheet key
                                                        // for cards dropped to make room
                                                        // for other slots.
            ],
            "freq": 1.0                         <---    // The odds that this outline will
                                                        // be chosen for the pack.
        },
        { ... }
    ],
    "slots": {
        "c": {
            "flags": [],                                // Identifies control options for
                                                        // the slot, if any.
            "options": [
                {
                    "struct": {"a": 1, "b": 2},         // This layout takes one card from
                                                        // the slot's "a" sheet and two
                                                        // from the "b" sheet.
                    "freq"  : 0.9
                },
                { ... }
            ],
            "sheets": {
                "a": [                          <---    // Contains the "a" sheet, in order.
                    [ "1", "def" ],             <---    // The first is collector number,
                                                        // the second is the set code.
                                                        // These two combined identify any
                                                        // unique Magic card.
                      "2"                       <---    // A lone string will use the
                                                        // default set code above.
                ],
                "b": [ ... ]
            }
        },
        "u": { ... },
        "r": { ... },
        "f": { "flags": [ "foil" ], ... }       <---    // All of the cards will be foiled.
    },
    "flag_data": {
        "duplicate_control": { ... },                   // See below for flag_data
        "sequenced"        : { ... }                    // structure and information on flags.
    }
}
```

# flag_data

## foil

This flag has no flag data. Just add it to the "flags" list in a slot. Each card drawn from that slot will be foiled.

## duplicate_control

- "slots_counts" is necessary, and maintains backwards compatibility with any future features in this flag.  
- "r" denotes the key of the accompanying slot.  
- "count" represents the number of cards in this sheet. This information is redundant, but passed here to save digging. If there are multiple sheets, use the largest size.  
- "max_len" represents the number of cards that each pack could take from the control list.  

In the example below, one pack creates ( 1 x 1 ) = 1 numbers, and 24 packs create ( 1 x 24 ) = 24 numbers, in a range of ( 0, 59 ) inclusive, representing the length of the sheet.  

All this data is used to create a sequence of non-overlapping random indices which will pull from whatever sheet is chosen from the slot indicated with the key.  
Multiple slots may use duplicate control independent of one another. Simply add their keys to the "slots_counts" object, and add "duplicate_control" to each slot which uses this feature.

```
"duplicate_control": {
	"slots_counts": { "r": {"count": 60, "max_length": 1} }
}
```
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