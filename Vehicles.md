# Vehicles

Vehicles are creatures that can carry other creatures. Even the ones that look like gameobjects are generally (always?) creatures, like the vehicles in Ulduar. The vehicle is technically an NPC that the player is usually given control over. In addition to serving as player mounts, or as quest material, vehicles can be a convenient solution when you need to temporarily replace a player's abilities with a new set. (Alternately, see spell aura 293, SPELL_AURA_OVERRIDE_SPELLS.) 

Vehicles are also convenient when NPCs need to move in a cluster and cannot be allowed to break away. One example is the eighteen Anchoring Crystals in stage 2 of the Broken Shore scenario. Each group of three needs to move in a circle along the same path, with equal angles between each member, while each crystal rotates on its own axis. Setting this up manually would be tedious. It's much easier to have a vehicle (109494) spawn the crystals as accessories at three equidistant points, and then rotate the vehicle with GetMotionMaster()->MoveRotate(). One disadvantage of this approach is that the NPCs are considered part of the vehicle and will not have their own GUIDs, so referring to a specific one can be annoying. 

## Structure
* Vehicles are listed in creature_template
* The way they drive is handled in Vehicle.db2
* Mounting and dismounting is described in VehicleSeat.db2 (optional)
* Accessories (such as other NPCs) are assigned in vehicle_template_accessory
* Seat locations are in vehicle_attachment_offset