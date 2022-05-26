# V3 Set File Structure

```
{
    "default_set": "abc",                       <---    // Default set code,
                                                        // listed to save space.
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
        "duplicate_control": { ... },                   // Consult the wiki page
        "sequenced"        : { ... }                    // for future flag options.
    }
}
```