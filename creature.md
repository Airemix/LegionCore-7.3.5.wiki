
### npcflag

**Flag**|**Hex Value**|**Integer Value**|**Comment**
:-----:|:-----:|:-----:|:-----:
UNIT\_NPC\_FLAG\_NONE|0x00000000|0|          
UNIT\_NPC\_FLAG\_GOSSIP|0x00000001|1| 
UNIT\_NPC\_FLAG\_QUESTGIVER|0x00000002|2| 
UNIT\_NPC\_FLAG\_UNK1|0x00000004|4| 
UNIT\_NPC\_FLAG\_UNK2|0x00000008|8| 
UNIT\_NPC\_FLAG\_TRAINER|0x00000010|16| 
UNIT\_NPC\_FLAG\_TRAINER\_CLASS|0x00000020|32| 
UNIT\_NPC\_FLAG\_TRAINER\_PROFESSION|0x00000040|64| 
UNIT\_NPC\_FLAG\_VENDOR|0x00000080|128| 
UNIT\_NPC\_FLAG\_VENDOR\_AMMO|0x00000100|256|100%, general goods vendor       
UNIT\_NPC\_FLAG\_VENDOR\_FOOD|0x00000200|512| 
UNIT\_NPC\_FLAG\_VENDOR\_POISON|0x00000400|1024|guessed          
UNIT\_NPC\_FLAG\_VENDOR\_REAGENT|0x00000800|2048| 
UNIT\_NPC\_FLAG\_REPAIR|0x00001000|4096| 
UNIT\_NPC\_FLAG\_FLIGHTMASTER|0x00002000|8192| 
UNIT\_NPC\_FLAG\_SPIRITHEALER|0x00004000|16384|guessed          
UNIT\_NPC\_FLAG\_SPIRITGUIDE|0x00008000|32768|guessed          
UNIT\_NPC\_FLAG\_INNKEEPER|0x00010000|65536| 
UNIT\_NPC\_FLAG\_BANKER|0x00020000|131072| 
UNIT\_NPC\_FLAG\_PETITIONER|0x00040000|262144|1 0xC0000 = guild petitions, 0x40000 = arena team petitions 
UNIT\_NPC\_FLAG\_TABARDDESIGNER|0x00080000|524288| 
UNIT\_NPC\_FLAG\_BATTLEMASTER|0x00100000|1048576| 
UNIT\_NPC\_FLAG\_AUCTIONEER|0x00200000|2097152| 
UNIT\_NPC\_FLAG\_STABLEMASTER|0x00400000|4194304| 
UNIT\_NPC\_FLAG\_GUILD\_BANKER|0x00800000|8388608|cause client to send 997 opcode     
UNIT\_NPC\_FLAG\_SPELLCLICK|0x01000000|16777216|cause client to send 1015 opcode (spell click)   
UNIT\_NPC\_FLAG\_PLAYER\_VEHICLE|0x02000000|33554432|players with mounts that have vehicle data should have it set
UNIT\_NPC\_FLAG\_MAILBOX|0x04000000|67108864|NPC will act like a mailbox (opens mailbox with right-click) 
UNIT\_NPC\_FLAG\_ARTIFACT\_POWER\_RESPEC|0x08000000|134217728|artifact powers reset        
UNIT\_NPC\_FLAG\_TRANSMOGRIFIER|0x10000000|268435456|transmogrification          
UNIT\_NPC\_FLAG\_VAULTKEEPER|0x20000000|536870912|void storage         
UNIT\_NPC\_FLAG\_WILD\_BATTLE\_PET|0x40000000|1073741824|wild battle pet        
UNIT\_NPC\_FLAG\_BLACK\_MARKET|0x80000000|2147483648|black market         

### npcflag2

**Flag**|**Hex Value**|**Integer Value**|**Comment**
:-----:|:-----:|:-----:|:-----:
UNIT\_NPC\_FLAG2\_NONE|0x00000000|0| 
UNIT\_NPC\_FLAG2\_UPGRADE\_MASTER|0x00000001|1| 
UNIT\_NPC\_FLAG2\_GARRISON\_ARCHITECT|0x00000002|2| 
UNIT\_NPC\_FLAG2\_AI\_OBSTACLE|0x00000004|4|AIObstacleMgr::Register
UNIT\_NPC\_FLAG2\_STEERING|0x00000008|8|CGUnit\_C::EnableSteering
UNIT\_NPC\_FLAG2\_SHIPYARD\_MISSION\_NPC|0x00000010|16| 
UNIT\_NPC\_FLAG2\_SHIPMENT\_CRAFTER|0x00000020|32| 
UNIT\_NPC\_FLAG2\_GARRISON\_MISSION\_NPC|0x00000040|64| 
UNIT\_NPC\_FLAG2\_TRADESKILL\_NPC|0x00000080|128| 
UNIT\_NPC\_FLAG2\_RECRUITER|0x00000100|256| 
UNIT\_NPC\_FLAG2\_CLASS\_HALL\_UPGRADE|0x00000100|512| 
UNIT\_NPC\_FLAG2\_CONTRIBUTION\_NPC|0x00000400|1024| 

### unit_flags

**Flag**|**Hex Value**|**Integer Value**|**Comment**
:-----:|:-----:|:-----:|:-----:
UNIT\_FLAG\_SERVER\_CONTROLLED|0x00000001|1|set only when unit movement is controlled by server - by SPLINE/MONSTER\_MOVE packets, together with UNIT\_FLAG\_STUNNED; only set to units controlled by client; client function CGUnit\_C::IsClientControlled returns false when set for owner
UNIT\_FLAG\_NON\_ATTACKABLE|0x00000002|2|not attackable
UNIT\_FLAG\_REMOVE\_CLIENT\_CONTROL|0x00000004|4|This is a legacy flag used to disable movement player's movement while controlling other units, SMSG\_CLIENT\_CONTROL replaces this functionality clientside now. CONFUSED and FLEEING flags have the same effect on client movement asDISABLE\_MOVE\_CONTROL in addition to preventing spell casts/autoattack (they all allow climbing steeper hills and emotes while moving)
UNIT\_FLAG\_PVP\_ATTACKABLE|0x00000008|8|allow apply pvp rules to attackable state in addition to faction dependent state
UNIT\_FLAG\_RENAME|0x00000010|16| 
UNIT\_FLAG\_PREPARATION|0x00000020|32|don't take reagents for spells with SPELL\_ATTR5\_NO\_REAGENT\_WHILE\_PREP
UNIT\_FLAG\_UNK\_6|0x00000040|64| 
UNIT\_FLAG\_NOT\_ATTACKABLE\_1|0x00000080|128|?? (UNIT\_FLAG\_PVP\_ATTACKABLE | UNIT\_FLAG\_NOT\_ATTACKABLE\_1) is NON\_PVP\_ATTACKABLE
UNIT\_FLAG\_IMMUNE\_TO\_PC|0x00000100|256|disables combat/assistance with PlayerCharacters (PC) - see Unit::\_IsValidAttackTarget, Unit::\_IsValidAssistTarget
UNIT\_FLAG\_IMMUNE\_TO\_NPC|0x00000200|512|disables combat/assistance with NonPlayerCharacters (NPC) - see Unit::\_IsValidAttackTarget, Unit::\_IsValidAssistTarget
UNIT\_FLAG\_LOOTING|0x00000400|1024|loot animation
UNIT\_FLAG\_PET\_IN\_COMBAT|0x00000800|2048|in combat?, 2.0.8
UNIT\_FLAG\_PVP|0x00001000|4096|changed in 3.0.3
UNIT\_FLAG\_SILENCED|0x00002000|8192|silenced, 2.1.1
UNIT\_FLAG\_CANNOT\_SWIM|0x00004000|16384|2.0.8
UNIT\_FLAG\_UNK\_15|0x00008000|32768| 
UNIT\_FLAG\_UNK\_16|0x00010000|65536| 
UNIT\_FLAG\_PACIFIED|0x00020000|131072|3.0.3
UNIT\_FLAG\_STUNNED|0x00040000|262144|3.0.3
UNIT\_FLAG\_IN\_COMBAT|0x00080000|524288| 
UNIT\_FLAG\_TAXI\_FLIGHT|0x00100000|1048576|disable casting at client side spell not allowed by taxi flight (mounted?), probably used with 0x4 flag
UNIT\_FLAG\_DISARMED|0x00200000|2097152|3.0.3, disable melee spells casting..., "Required melee weapon" added to melee spells tooltip.
UNIT\_FLAG\_CONFUSED|0x00400000|4194304| 
UNIT\_FLAG\_FLEEING|0x00800000|8388608| 
UNIT\_FLAG\_PLAYER\_CONTROLLED|0x01000000|16777216|used in spell Eyes of the Beast for pet... let attack by controlled creature
UNIT\_FLAG\_NOT\_SELECTABLE|0x02000000|33554432| 
UNIT\_FLAG\_SKINNABLE|0x04000000|67108864| 
UNIT\_FLAG\_MOUNT|0x08000000|134217728| 
UNIT\_FLAG\_PREVENT\_KNEELING\_WHEN\_LOOTING|0x10000000|268435456| 
UNIT\_FLAG\_PREVENT\_EMOTES|0x20000000|536870912|used in Feign Death spell
UNIT\_FLAG\_SHEATHE|0x40000000|1073741824| 
UNIT\_FLAG\_UNK\_31|0x80000000|2147483648| 

### dynamicflags

**Flag**|**Hex Value**|**Integer Value**|**Comment**
:-----:|:-----:|:-----:|:-----:
UNIT\_DYNFLAG\_NONE|0x0000|0| 
UNIT\_DYNFLAG\_HIDE\_MODEL|0x0001|1|Object model is not shown with this flag
UNIT\_DYNFLAG\_NOT\_SELECTABLE\_MODEL|0x0002|2| 
UNIT\_DYNFLAG\_LOOTABLE|0x0004|4| 
UNIT\_DYNFLAG\_TRACK\_UNIT|0x0008|8| 
UNIT\_DYNFLAG\_TAPPED|0x0010|16|Lua\_UnitIsTapped
UNIT\_DYNFLAG\_SPECIALINFO|0x0020|32|Tooltip lists extra information like HP
UNIT\_DYNFLAG\_REFER\_A\_FRIEND|0x0040|64| 
UNIT\_DYNFLAG\_DISABLE\_SAME\_INTARACT|0x0080|128|Example: seat on friend mount