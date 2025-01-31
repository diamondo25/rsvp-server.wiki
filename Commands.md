# Commands

```
<findtype> <value> -- Find a user based on the information given.
findtype:
 - userid -- value is the userid
 - charname -- value is a character name
 - charid -- value is the character id

<banreason> -- Enter a banreason
- 1 / ct / h / hack/ hax -- Ban for hack reason
- 2 / bot / botting / macro -- Ban for macro reason
- 3 / promo / ad / ads / advertisement -- Ban for ads
- 4 / haras / harasment / harass / harassment -- Ban for harassment
- 5 / trol / trolling / curse / badlanguage -- Ban for cursing
- 6 / scamming / scam -- Ban for scamming
- 7 / ks / mc / multiclient / misconduct -- Ban for misconduct
- 8 / sell / rwt / irlmoney -- Ban for illegal cash transaction
- 9 / moneyloundry / icash -- Ban for illegal charging/funding. (including typo)

```

# level 1

## /m, /map, /goto
```
/m -- Show current mapid
/m <mapid> -- Go to given mapid
/m here -- Rejoin the map
/m town -- Go to the map's town (eg henesys from hhg1)
/m <mapid|here|town> <charname> -- Invoke the effect on the given character, eg teleport Noob to town with /m town Noob
```

## /chase, /warp, /warpto
```
/chase <charname> -- Teleport to the given character
```

## /randomchase, /randomchaseall
```
/randomchase -- Teleport to a random character in this channel
/randomchaseall -- Teleport to a random character, including GMs, in this channel
```

## /chasehere, /warphere
```
/chasehere <charname> -- Teleport the given character to yourself
```

## /online
```
/online -- Report players online
```

Example:
```
Players online (2):
Playing (3): player1, player2, player3
AFK (1): sleeper
Husk (2): FMShop1, FMShop2
GMs: Diamondo25
```

## /dc, /kick
```
/dc <charname> -- disconnect the character
```

## /banhelp
```
/banhelp -- Show ban explanation
```

## /permban, /permaban
```
/permban <findtype> <value> (banreason) -- Permaban something 
```

## /suspend, /tempban, /ban
```
/suspend <findtype> <value> <hours> (banreason) -- Ban something for <hours> hours
```

## /unban
```
/unban <findtype> <value> -- Unban something
```

## /muteban, /mute
```
/muteban <findtype> <value> <hours> (mutereason) -- Mute something for the given hours
```

## /unmute
```
/unmute <findtype> <value> -- Unmute something
```

## /hackmute
```
/hackmute <charname> <hours> -- Mute hack warnings for the given hours
```

## /hackunmute
```
/hackunmute <charname> -- Stop muting hack warnings
```

## /movetracepet, /movetraceplayer, /movetracemob, /movetracesummon
```
/movetraceplayer <findtype> <value> <amount> -- Packettrace the given character for the given type, for x amount of packets
```

## /w, /warn
```
/w <charname> <message...> -- Send a warning popup to the given character
```

## /wm, /warnmap
```
/wm <message...> -- Send a warning popup to all characters in the map
```

## /maxskills
```
/maxskills -- Get max skill level of all skills, except GM Hide
```

## /job
```
/job <jobid> -- Change job to the given jobid, eg 500 for GM
```

## /mp, /hp, /str, /dex, /int, /luk, /ap, /sp, /lvl, /level
```
/.. <value> -- Change your stat to the given value 
```

## /addsp
```
/addsp <amount> -- Add <amount> SP to your character
```

## /maxslots
```
/maxslots -- Get all inventory slots maxed to 100
```

## /maxstats
```
/maxstats -- Get 30k HP, MP, luk, str, int, dex, and 2000 SP
```

## /pos, /pos1, /pos2, /pos3
```
/pos -- Report your current location
```

## /undercover
```
/undercover <0|1> -- Toggle being undercover, hiding your GM effects and always stay unhidden
```

## /autohide
```
/autohide <0|1> -- Toggle if you autohide when changing maps
```

## /h, /hide
```
/h <0|1> -- Toggle hide
```

## /guildreload
```
/guildreload -- Reload guild data from database
```

## /whowashere
```
/whowashere -- Report which players have been in the current map
```

## /run, /runscript
```
/runscript <scriptname> -- Execute npc script
```

## /event
```
/event -- Start "event" script
```

## /discordmsg
```
/discordmsg <msg...> -- Send a discord trace message
```

## /itemcount
```
/itemcount <itemid> -- Report how much of <itemid> you have
```

## /god, /godmode
```
/god <0|1> -- Nullify the damage taken
```

## /fd, /fixeddamage, /fixdamage, /fixdam, /fixeddmg
```
/fd <amount> -- Change the damage shown to other characters as the given amount. Set to -1 to disable.
```

## /fart
```
/fart -- Create a poisonmyst cloud on your location
```

## /reset, /resetmap
```
/reset <0|1> -- Trigger map reset, and optionally shuffle reactors
```

## /memo, /sendmemo
```
/memo <charname> <msg...> -- Send memo to the character
```

## /renameplayer, /renamechar, /charrename
```
/renameplayer <oldname> <newname> -- Apply namechange
```

## /utf8test
```
/utf8test -- Show popup for testing UTF-8 characters
```

# level 2

## /create, /item
```
/create <itemid> <amount> -- Give yourself the x amount of itemid.
/create <itemid> <fill|full|max>  -- Give yourself full slots of the itemid.
```

## /summon, /spawn
```
/summon <mobid> (amount) -- Summon 1 or amount of mobid
```

## /varset
TODO
```
/varset 
```

## /npcvarset
```
/npcvarset <npcid> <variable> <value> -- Set the NPC variable
```

## /npcvarget
```
/npcvarget <npcid> <variable> -- Print the NPC variable
```