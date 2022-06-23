# Development
Zonemod is a config created and maintained by [Sir](https://steamcommunity.com/id/SirPlease/) and is as of writing, currently the only config with active to semi-active development.  
Development started in **2017** and started with **Acemod** as a baseline, making changes from there on out.

Contributions are often made by other developers in the community, which come in the form of:
* New plugins that provide new features.
* Fixes for issues/exploits.
* Extensions that provide more functionality and ease of access.
* Map changes.

# Features/Changes
Zonemod has plenty of features and changes that drastically alter gameplay, with the aim of making the game much harder on survivors, but not impossible.   
We'll be going over these down below.

### General Features/Changes
* Survivors are able to fire their guns while on ladders.
* Survivors can reload their weapons on ladders, except for the shotgun.

### Scoring System
Scoring is now determined by multiple factors, rather than just distance and a tiebreaker.  
**Protip:** Make use of the `!mapinfo` command in chat, or simply bind `sm_mapinfo` to a key.  

* Map Distance.
* (Health Bonus + Damage Bonus) x Survivor Multiplier.
  * Health Bonus is a bonus pool that is **75%** of (Map Distance x 2).
    * Damage done to permanent health (non-bleeding health) will lower this score.
  * Damage Bonus is the remaining **25%** of (Map Distance x 2)
    * Damage done to temporary health (bleeding health) will lower this score. (Damage done to incapacitated players doesn't count)
    * Incapacitating a player will also lower this score.
* Pill Bonus.
  * Pill Bonus is an additional bonus pool that simply consists out of how many pills the Survivors still have on them.
  * Bonus per Pill is 15, 20, 25, 30, 35, 40 (Based on Map Distance, 15 being for 300, 20 for 400, etc.)

### Weapons/Items
* Tier 2 Weapons are removed, leaving just the uzis and shotguns in play.
  * Pump Shotgun changes:
    * **16** Pellets per shot, with **17** damage each (Vanilla: **10** Pellets, **25** damage)
    * Scatterpitch **3**, Scatteryaw **5** (Vanilla: Scatterpitch **5, Scatteryaw **7.5**)
    * Static bullet spread.
  * Chrome Shotgun changes:
    * Scatterpitch **4.5**, Scatteryaw **5.5** (Vanilla: Scatterpitch **3**, Scatteryaw **5**)
    * Static bullet spread.
  * Uzi changes:
    * Spread per shot set to **0.26** (Vanilla: **0.32**)
    * Maximum spread while moving set to **2.45** (Vanilla: **3**)
    * Damage per shot set to **23** (Vanilla: **20**)
    * Damage dropoff coefficient set to **0.78** (Vanilla: **0.84**)
    * Reload speed set to **1.75s** (Vanilla: **2.24s**)
  * Silenced SMG changes:
    * Spread per shot set to **0.28** (Vanilla: **0.4**)
    * Maximum spread while moving set to **2.6** (Vanilla: **3**)
    * Damage dropoff coefficient set to **0.81** (Vanilla: **0.84**)
    * Reload speed set to **1.92s** (Vanilla: **2.24s**)
* Uzis are limited to 3. (Counts both Uzi and Silenced SMG)
* Shotguns are limited to 3. (Counts both Pump and Chrome Shotguns)
* Deagle/Magnum is limited to 1.
* All throwable items have been removed (Pipe bombs, molotovs, bile bombs)
* All gascans and propane tanks removed.
* Healthkits have been removed, Survivors receive pills after the round goes live.
* There are a maximum of **2** Pain Pills spawns per map.
* Pain Pills now apply temporary health overtime instead of instantly. (2HP every 0.1s for 2.5s)
* Adrenaline has been removed.
* Melee Weapon changes:
  * Melees do **210** damage to Tank per swing (Vanilla: **300**)
  * Melees do **350** damage to Chargers and can't full level them anymore.

### Infected
* **Common Infected:**
  * Uncommon Infected have been removed. (Clown, Riotcop, Mudmen, etc.)
* **Witch:**
  * The witch has been removed.
     * This has been done because she's simply far too buggy in terms of pathing and targeting (increased issues due to changes to tickrate and `nb_update_frequency` which is needed to keep everything smooth for players that use low `cl_interp`.
