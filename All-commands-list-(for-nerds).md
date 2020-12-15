### The list of _almost_ all commands & information about 'em.
***
I advice you to use Ctrl + F to search for command here, if you don't want to read the whole thing.

- Modes `m` | `mod` | `mode` | `state`: Sets the current presets optimization to \<num\>; \<num\> can be:
  - `0` \| `off`: Turns off preset optimization.
  - `1` \| `one`: Activates hiding all effects
  - `2` \| `two`: Activates hiding players' skills, their effects, projectiles, damage numbers
  - `3` \| `three`: Activates hiding all players & their skills, effects, projectiles, damage numbers.

- Hit `hit`: Sets the current hit effect to \<hxa\>; \<hxa\> can be:
  - `me`: Turns off showing own (Self) skill hit effect.
  - `other`: Turns off showing other players skill hit effect.
  - `damage`: Turns off showing damage numbers.
  - `all`: Turns off showing all kind of hit effects (Includes all above 3).

- Fireworks `firework` | `fps fireworks`: If enabled, Prevent dragon fireworks from showing in your client. (the barrel and the flying thingy).

- Hide & Show `hide` | `show` : `hide`/`show`: if followed by Player\|Class\|Role hides/shows that Player\|Class\|Role.

- Guild-logos `guildlogo`: If enabled, Prevent Guild logos from loading in your client.

- Party `party` | `p`: if enabled, hides everyone but your party(or raid) members.

- Monsters Death Animation `monsterdeathani`: if enabled, Prevent the death animations for monsters from appearing in your client.

- Style `style` | `custome`: if enabled, Removes all costumes, titles & Removes the "shiny" icons above npcs heads, also make fixed mount shape for all other players mounts.

- Npc zoom-ins `npczoom`: if enabled, Prevent the annoying auto camera zoom-in on npcs, in others words, it blocks the Action-scripts for all npcs except teleportal ones.

- Raid auto state `raid`: if enabled, Automatically change mode to 2 as soon as your party gets 18 members or above, and auto revert back(if you didn't change it manually) to last mode when it drops below 18.

- List `list`: Prints out list of hidden players, classes, and roles.

- Others Summons `sums other`: if enabled, Prevent showing any summon for npcs(Thralls, Heal-bot, Turrets etc.) from other players.

- Own summons `summons me`: if enabled, Prevent showing any summon for npcs from you.

- Skill `skill`: if enabled, Prevent showing any blacklisted skills.
  - `blacklist`: Toggles on/off for hiding blacklisted skills. (As alternative, there is the command `fps b`, to toggle this option only as shortcut).
  - `class <cla>`: if \<cla\> is a valid class name, it turns on/off showing any skill for that class.

- Npc `npc` | `npcs`: if enabled, Prevent showing any blacklisted npc.
  - `hide <hz> <ti>`: adds or removes to the npcs blacklist. \<hz\> is the hunting zone and \<ti\> is the template id.

- Abnormal `abn`: if `all` enabled, Prevent showing other peoples effects.
  - `blacklist`: if you type `/!fps abn blacklist` it will trigger on/off blacklist hidden/shown.
  - `blacklist <x> <xx>`: \<x\> can be 'add' to add or 'remv' to remove from the blacklist, \<xx\> is the abnormal id.

- Proj `proj`: if `all` enabled, Prevent showing any projectiles.
  - `blacklist`: if you type `/!fps proj blacklist` it will trigger on/off blacklist hidden/shown.
  - `blacklist <z> <zz>`: \<z\> can be 'add' to add or 'remv' to remove from the blacklist, \<zz\> is the projectile id.

- Drops `fps drops`: if enabled, Prevent the blacklisted drops of other players from showing, the default list has mystic motes of all levels.
  - `hide <v>`: adds or removes to the drops blacklist. \<v\> is the item id.

- ScreenAbns `blur`: if enabled, Prevent the blacklisted annoying blur screen effects of your character from showing, the default list has couple of ids I picked 'em by hand, additional explanation about them can be found in `settings_migration`.
  - `hide <b>`: adds or removes to the Screen-Abns blacklist. \<v\> is the item id.

- GUI `gui`: It has these & much more, not need to bother with details, these are important ones you should know:
  - `gui npc <letterx>`: Will show a list of available npcs that has that letterx in their names, be aware, names are case-sensitive due to that huge amount of npcs.
  - `gui npcsearch <letters>`: if \<letters\> exist, it will show a list of available npcs with names that **starts with** that letters, letters are case-sensitive.
- PvpTraps `pvptraps`: By Default, the pvp traps are projectiles, so activating hide all projectiles or fps mode 2+ will auto hide all projectiles(which will hide the traps too). With this option enabled, it will prevent the pvp traps from getting hidden by all projectiles option.
- `pet` \| `servant`
  - `none`: if enabled, Prevent showing any summon for pets from other players.
  - `me`: if enabled, Prevent showing any summon for pets from self.
- `guardian`: if enabled, it sets state 2 whenever you enter guardian area, and it re-set old state when you leave he area unless you change it manually to 3 or so.
- `muteothers`: if enabled, mutes other user's character voice, which includes the 'screams' during skill casting, emote/idle/movement voices, and so on. (PS. doesn't mute the skills voice, this needs mode 2 to be enabled).
- `petspopup`: if enabled, prevents partners from making those speech pop up balloons.
- `stream`: if enabled, It stops the messages from appearing in-game, so you don't see any single proxy message when playing. (There will still be note about it in console log though).