Equipment groups are essentially loot pools, which can be automatically generated based on set parameters, manually created using IDOverrides, or a mix of both.

---

>> `Icon=` 
>
> Type: String
>
> This is the name of the icon (in your character file) that will be displayed in the TNH item spawner

---

>> `Category=` 
>
> Type: String (Enum)
>
> Set this to whatever category of item you want to spawn in this pool
>
> Options:
> - Uncategorized
> - Firearm
> - Magazine
> - Clip
> - Cartridge
> - Attachment
> - SpeedLoader
> - Thrown
> - MeleeWeapon
> - Explosive
> - Powerup
> - Target
> - Tool
> - Firework
> - Ornament

---

>> `MinAmmoCapacity=` 
>
> Type: Int
>
> This is the minimum ammo capacity of weapons that will be added to the table
>
> ***NOTE:*** If you are spawning something other than weapons in this pool, set this to `-1`

---

>> `MaxAmmoCapacity=` 
>
> Type: Int
>
> This is the maximum ammo capacity of weapons that will be added to the table
>
> ***NOTE:*** If you are spawning something other than weapons in this pool, set this to `-1`

---

>> `IsBlanked=` 
>
> Type: Bool
>
> Unknown what this does, but set to false by default

---

>> `SpawnsInSmallCase=` 
>
> Type: Bool
>
> If true, items from this object pool will spawn in a small case when purchased at the TNH item spawner

---

>> `SpawnsInLargeCase=` 
>
> Type: Bool
>
> If true, items from this object pool will spawn in a large case when purchased at the TNH item spawner

---

>> `UseIDListOverride=` 
>
> Type: Bool
>
> If true, this object pool will use items from the `IDOverride` list instead of automatically generating

---

>> `IDOverride=` 
>
> Type: List\<String\>
>
> A list of ObjectIDs that will be added to this pool. ObjectIDs can be found in the "ObjectIDs.txt" file generated in the CustomCharacter folder

---

>> `Eras=` 
>
> Type: List\<String\>
>
> Set this to the eras of weaponry you want to spawn in this pool
>
> Options:
> - None
> - Colonial
> - WildWest
> - TurnOfTheCentury
> - WW1
> - WW2
> - PostWar
> - Modern
> - Futuristic
> - Medieval

---

>> `Sets=` 
>
> Type: List\<String\>
>
> Set this to the object set of weaponry you want to spawn in this pool
>
> Options:
> - Real
> - GroundedFictional
> - SciFiFictional
> - Meme
> - MF
> - Holiday
> - TNH

---

>> `Sizes=` 
>
> Type: List\<String\>
>
> Set this to the sizes of weaponry you want to spawn in this pool
>
> Options:
> - None
> - Pocket
> - Pistol
> - Compact
> - Carbine
> - FullSize
> - Bulky
> - Oversize

---

>> `Actions=` 
>
> Type: List\<String\>
>
> Set this to the action types on the weaponry you want to spawn in this pool
>
> Options:
> - None
> - BreakAction
> - BoltAction
> - Revolver
> - PumpAction
> - LeverAction
> - Automatic
> - RollingBlock
> - OpenBreach
> - Preloaded
> - SingleActionRevolver

---

>> `Modes=` 
>
> Type: List\<String\>
>
> Set this to the firing modes on the type of weaponry you want to spawn in this pool
>
> Options:
> - None
> - SemiAuto
> - Burst
> - FullAuto
> - SingleFire

---

>> `ExcludeModes=` 
>
> Type: List\<String\>
>
> Set this to the firing modes you ***don't*** want on the weaponry you want to spawn in this pool
>
> Options:
> - None
> - SemiAuto
> - Burst
> - FullAuto
> - SingleFire

---

>> `Feedoptions=` 
>
> Type: List\<String\>
>
> Set this to the feed options of weaponry you want to spawn in this pool
>
> Options:
> - None
> - BreachLoad
> - InternalMag
> - BoxMag
> - StripperClip
> - EnblocClip

---

>> `MountsAvailable=` 
>
> Type: List\<String\>
>
> Set this to the mounting types on the weaponry you want to spawn in this pool
>
> Options:
> - None
> - Picatinny
> - Russian
> - Muzzle
> - Stock
> - Bespoke

---

>> `RoundPowers=` 
>
> Type: List\<String\>
>
> Set this to the round powers of the weaponry you want to spawn in this pool
>
> Options:
> - None
> - Tiny
> - Pistol
> - Shotgun
> - Intermediate
> - FullPower
> - AntiMaterial
> - Ordnance
> - Exotic
> - Fire

---

>> `Features=` 
>
> Type: List\<String\>
>
> Set this to the types of attachment features for the attachments you want to spawn in this pool
>
> ***NOTE:*** I'm pretty sure this is only used if the pool is for attachments, not weapons
>
> Options:
> - None
> - IronSight
> - Magnification
> - Reflex
> - Suppression
> - Stock
> - Laser
> - Illumination
> - Grip
> - Decoration
> - RecoilMitigation
> - BarrelExtension
> - Adapter
> - Bayonet
> - ProjectileWeapon
> - Bipod

---

>> `MeleeStyles=` 
>
> Type: List\<String\>
>
> Set this to the types of melee styles for melee weapons you want to spawn in this pool
>
> Options:
> - None
> - Tactical
> - Tool
> - Improvised
> - Medieval
> - Shield
> - PowerTool

---

>> `MeleeHandedness=` 
>
> Type: List\<String\>
>
> Set this to the handedness (number of hands used to hold) for melee weapons you want to spawn in this pool
>
> Options:
> - None
> - OneHanded
> - TwoHanded

---

>> `MountTypes=` 
>
> Type: List\<String\>
>
> Set this to the types of mounts that can be attached to for attachments you want to spawn in this pool
>
> Options:
> - None
> - Picatinny
> - Russian
> - Muzzle
> - Stock
> - Bespoke

---

>> `PowerupTypes=` 
>
> Type: List\<String\>
>
> Set this to the types of powerups you want to spawn in this pool
>
> Options:
> - None
> - Health
> - QuadDamage
> - InfiniteAmmo
> - Invicibility
> - GhostMode
> - FarOutMeat
> - MuscleMeat
> - HomeTown
> - SnakeEye
> - Blort
> - Regen
> - Cyclops
> - WheredIGo
> - ChillOut

---

>> `ThrownTypes=` 
>
> Type: List\<String\>
>
> Set this to the types of throwables you want to spawn in this pool
>
> Options:
> - None
> - ManualFuse
> - Pinned
> - Strange

---

>> `ThrownDamageTypes=` 
>
> Type: List\<String\>
>
> Set this to the damage types of throwables you want to spawn in this pool
>
> Options:
> - None
> - Kinetic
> - Explosive
> - Fire
> - Utility

---

>> `Objs[]` 
>
> Type: List\<FVRObject\>
>
> Unused, but still ***must*** be declared in the character file