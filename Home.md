# Welcome to the cera wiki!

## Starlight / packcreator

### V2 Set File Structure
```
{
    "set_code": "abc"          <--- // Three character set code.
                                    // Used for every card in the pack,
                                    // except those pulled from the extras_sheets_odds.
    "distributions_odds": [
        [ {"c": 10}, 0.8 ],    <--- // This pack outline has an 80% chance of occurring.
                                    // The pack will contain 10 commons and nothing else.
        [{
            "c": 9,            <--- // For commons and uncommons, this number helps
                                    // identify what should be in the drops section.
                                    // The key determines what sheets are in the pack.
            "f": 1,            <--- // Foils, rares, and the extra slot do
                                    // care about the number.
            "drops": {"c": 1}  <--- // One random sheet from the ABCD_commons will
                                    // have the number of cards it adds to the pack reduced
                                    // by one to make room for the additional foil.
        }, 0.2],
    ],
    "ABCD_commons_odds":[
        [
            [ {"a": 2}, 1.0 ], <--- // This selection of commons will take
                                    // two cards from the commons' A sheet.
            [ {"b": 2}, 1.0 ]       // It has an equal chance of being chosen
                                    // against the other ABCD.
        ]
    ]
    "ABCD_common_sheets": {
        "a": [ "1", "2" ],     <--- // The A common sheet, in order.
        "b": [ "3", "4" ]
    },
    "ABCD_uncommon_odds": [ ... ],  // Identical to the ABCD_commons_odds.
    "ABCD_uncommon_sheets": { ... },// Identical to the ABCD_commons_sheets.
    "rare_slot_odds": [ ... ],      // Identical to the ABCD_commons_odds.
    "rare_slot_sheets": { ... },    // Identical to the ABCD_commons_sheets.
    "foil_sheets_odds": [
        [ ["5", "6"], 1.0 ]    <--- // This list of foils has a 100% chance of
                                    // having a card taken from it,
                                    // if there is an "f" in the distribution.
    ],
    "extras_sheets_odds": {
        "special": [           <--- // Put "special" or any namespace other
                                    // than c, u, r, or f to identify this slot.
            [ ["7"], ["8"] ],       // Then identify the sheets and
            [  1.0 ,  1.0  ],       // their odds of being chosen,
            "def"                   // along with their set code.
        ]
    }
}
```

### V3 Set File Structure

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
        "duplicate_control": { ... },
        "sequenced"        : { ... }
    }
}
```

## Glintwing / drafthandler

## Future features