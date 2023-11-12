# Glintwing
## Opening a draft event
Use the command ``/draft`` while the bot is online. There are four options.  
``title`` is the name of the draft event. This can be something like "Ravnica Chaos Draft" or "Fun Times on Thursday".  
``tag`` categorizes your draft. If you want to add or remove your tag, message an admin on Discord.  
``desc`` is a short description of your draft. Use it to advertise, to talk about the special rules, whatever. Be brief.  
``rounds`` selects how many rounds you expect to play. A normal draft has three rounds, and is the default if you do not enter a number.  
``cube_id`` allows you to link a CubeCobra cube to the draft using its short ID. This will be visible on Bloodrite, the website.  
``set_code`` allows you to link a Magic set to the draft. For example, Mirage's code is ``mir``. This will be visible on Bloodrite, the website.
 
## Signing up
Once the draft message is posted, any joining players should click the green ``JOIN`` button.  
If they wish to drop before it begins, they can click ``DROP``. The host cannot drop.  
Once all players are joined, the host may click ``BEGIN``.  
![starting display](https://cdn.discordapp.com/attachments/874299329412747324/1016356460961202216/unknown.png)

## Playing a round
The bot will post each set of pairings in its message embed.  
Once players play their matches, they can click into the select menu to report which games they won. Either player may report their games.  
Again, dropping players may click ``DROP``. If a player did not drop before the round started but does not play their games, their opponent may select the ``LATE BYE`` option. **The LATE BYE option is irreversible.** Select that option as late as possible.  
The host may use the bottom select menu to manually toggle a player's drop status if they are unavailable.  
Once all results are reported, the host can click the ``NEXT`` button to advance to the next round. It is recommended that the host do a final verbal check with each player to ensure that results are accurate.  
If the host wants to cut the draft short without playing any more rounds, they can use the ``TRIM`` button. **The TRIM button is irreversible.** This will cause the current round to become the final round.  
![in game view](https://cdn.discordapp.com/attachments/874299329412747324/1016358226725449788/unknown.png)

## Ending the event
After the chosen number of rounds are all completed, the bot will end the event automatically.  
The final message will contain each player's final scores and other statistics.  
The draft's JSON representation will be printed to console, and saved as a JSON file to disk.  
![final screen](https://cdn.discordapp.com/attachments/874299329412747324/1016359106279383050/unknown.png)