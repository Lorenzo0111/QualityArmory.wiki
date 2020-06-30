# Getting Started
First of all, welcome to QualityArmory (QA). If you have had any experience with Crackshot, then you will know about their wiki and how they set up their configs. Unlike Crackshot, QA's config for guns is straight forward. Because of this, we will simply jump into an existing gun file to better explain all of the bits in it. **I highly recommend, if you are creating a new gun, that you first copy an existing gun, instead of creating a new one from scratch.** For this example, we will be looking at the AK47:

`Test`
name: ak47
displayname: '&6AK47'
material: CROSSBOW
id: 4
variant: 0
craftingRequirements:
- IRON_INGOT,0,15
- REDSTONE,0,5
weapontype: RIFLE
weaponsounds: bulletmedium
_VALID_WEAPON_TYPES: 'PISTOL, SMG, RPG, RIFLE, SHOTGUN, FLAMER, SNIPER, BIG_GUN, GRENADES,
  SMOKE_GRENADES, FLASHBANGS, INCENDARY_GRENADES, MINES, MELEE, MISC, AMMO, HELMET,
  MEDKIT, LAZER, BACKPACK, PARACHUTE, CUSTOM, '
enableIronSights: true
ammotype: '762'
damage: 3
maxbullets: 40
price: 5000
sway:
  sneakModifier: true
  moveModifier: true
  runModifier: true
  defaultValue: 0.19
  defaultMultiplier: 2
  unscopedModifier: 1
firerate: 2
isAutomatic: true
bullets-per-shot: 1
recoil: 2.0
invalid: false
durability: 1000
setZoomLevel: 0
delayForReload: 1.5
delayForShoot: 0.3
maxBulletDistance: 200
unlimitedAmmo: false
LightLeveOnShoot: 14
particles:
  bullet_particle: REDSTONE
  bullet_particleR: 1
  bullet_particleG: 1
  bullet_particleB: 1
  bullet_particleMaterial: COAL_BLOCK
Version_18_Support: false
ChargingHandler: none
addMuzzleSmoke: true
drop-glow-color: none
headshotMultiplier: 3.5
swayMultiplier: 2
weaponsounds_volume: 4
lastModifiedByQA: 1592069061387
KilledByMessage: '%player% was shot by %killer% using an %name%'
``

Now, this may seem like a lot at first, but lets break down each bit:

# Main values

## -Name
This is the internal name for the weapon. This is what QA will use whenever you need to access this gun from a command. Its recommended that it remains all lower case without spaces, but you can add upper case letters if you wish.

## -Displayname
This is what will be displayed on the item when you get it in-game. ChatColors are supported.

## -Material
This is the material that will be used for the weapon. 

## -ID
Now this is where it get a bit complicated. If you're on 1.13 or lower, this represents the item durability that will be used for the item. For 1.14 and up, this will be the CustomModelData value that will be associated with the item. This is what will give the model the specific texture if you use a custom resourcepack.

## -Variant
This is the variant tag. This is used if you want to create multiple items with the same item data, but give them different values.

### 
For creating a new item, this is all you need to worry about. The rest are values