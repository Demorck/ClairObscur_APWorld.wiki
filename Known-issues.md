To fix some issues, you will need [the save editor](https://www.nexusmods.com/clairobscurexpedition33/mods/201)

## Locations not been sent
_Fix it by sending the command: `/send_location <player_name> <location_name>` into the AP console. Only admin and the host can do that_

## My characters doesn't have skills at the beginning
Restart the game.

## Esquie have one more progressive rock (fly but poptracker says that i only have corals)
Yeah, vanilla esquie location gives one progressive rock for no reason. I'm investigating that. Not a big deal though

---

# Before (<= v0.2.1 - client mod)

## The location is not there
Some locations, sometimnes, not spawn. There are the known ones:
* Cemetery: Defeat the Nevron
* Forgotten Battlefield: Fort Ruins - In left ruins near dead end

## I'm starting with Someone but i have Gustave
Like the setup guide said, you need to press CTRL + F2 when you get to Spring Meadows. If it doesn't work (and it works, tested with multiple setups, multiple cases), you can send your characters with this command:

_Fix it by sending the command: `/send <player_name> <item_name>` into the AP console. Only admin and the host can do that_

## Some items are not been received (particularly at the beginning)
After the festival, it's a turning point and it's the place where a lot of issues can occur. 
* Close the game
* Go on `\Expedition 33\Sandfall\Binaries\Win64\`
* Open the most recent json file (the seed_slot.json)
* Change the value of "last_received" and "last_save" to -1 and save the file
* Reopen the game, connect, load your game (it should resend all your items)
* If doesn't work, try pressing CTRL + F2

## Can't enter Flying waters because of Lune
If you have already camp and an another cinematic has been played. The most efficient way to enter FW is by changing your location with the save editor

## I'm in the Curator area after Flying Water
Just press the "I'm stuck (stepbro)" button in the pause menu

## Verso has been nerfed after Lampmaster
Yeah.. He gets Gustave stats. Use the save editor

## I'm getting Esquie's Abilities without having rock
Some areas (like after SWC) gives Esquie's abilities and for now, i can't remove abilities, only apply them (yeah, the game is weirdly coded)

## Can't access to Lune and Monoco relationship areas
Yeah, use a save editor for now or increate their relationship

## I get a crash
It happens, sorry. The game is generous with save, so it's not a big deal i guess

## MY GAME KEEPS SAVING / DOESN'T SAVE ANYMORE
Press CTRL + F1 to force a save.