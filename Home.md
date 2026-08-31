## Bodega™ Persistent Shops Wiki
***
**What is Bodega™ Persistent Shops?**
A Persistent Cyberpunk RED bodegas with protected vendor purses/actor ledgers, serialized GM-authoritative purchases and live stock updates, Actor-wide and specific-Token vendor bindings with canvas-level configurable player modifier-click access plus GM Token HUD controls, per-Bodega preferred-customer discounts for specific Actors regardless of Role, package-aware proportional buybacks for ammo/stacked goods with an active-GM review/approval workflow for unverified stacks, Fixer/Operator pricing and optional automatic high-price Fixer gating, static + dynamic inventory, multiple RollTable/pack sources, Simple Calendar customer traffic and daily restocking, scrollable curated-source search, direct Monk's Active Tile binding, and a tile-friendly API.

***

* Installation
* Creating a Bodega
* Options
* Static Bodega
* Dynamic Bodega
* Tile Binding
* Token Binding
* Bodega Deletion

***
# Installation of Bodega™ Persistent Shops 

Open Foundry, back up your current world first, then under 'Add-on Modules', select 'Install Module', use the manifest URL provided [manifest](https://github.com/LtAtasEDO/Bodega-Persistent-Shops/releases/latest/download/module.json), select 'Install'. Restart Foundry and open your world, under 'General Information' tab, select 'Select Modules', Find Bodega™ Persistent Shops and enable then save.

***
# Creating a Bodega

1. Under Token Controls
2. Select Bodega™ Manager
3. Select 'New Bodega'
4. Insert name of choice, use ID for Monks triggers on tiles (best for static), can update ID to custom ID if preferred
5. Insert Compendium pack keys/Roll Table UUID/name/pack keys (pre-populated if defaults are utilized in Options) (run a 'Test Roll' if desired)

***

# Tile Binding
1. If opening Bodega for the first time ever or if deleted Helper, click on 'Create/Update Helper'
2. Ensure Monk's Active Tile Triggers Game Settings 'Drop Item on Canvas" and 'Drop Macro on Canvas' is enabled'
3. Drag 'Bodega™ — Open Bound Tile Macro' onto scene from Macros Directory (Small Folder Next to Macro Hot Keys)
4. Under Tile Controls, 'Select Tiles' function, click on the semi-transparent tile you dragged on scene, double click on Tile, under Tile Image or Video, update to your choice of Bodega Tile Image or supplied bodega.webp asset found under `modules/bodega/assets`
5. In the same Tile Menu, select 'Triggers', update 'Actions' tab, change Run as from GM to 'Triggering Player'
6. 'Update' then reopen the Tile and click the 'Save As Template' button next to the Update Tile button. Name as you please like, Bodega Open Bound Tile
7. Open bound tile is now stored to pull for all future Bodegas as needed from Tile Templates.
8. Click the 'Bind Selected Tile(s)' button while on your recently created Bodega Tile and enjoy!
9. For ID (for triggers), Copy tile script, create macro and name it your bodega and save it, double click your freshly dropped Tile and under Triggers, Actions, edit, Run Macro, Select Entity, choose your newly saved Tile script. and it'll open directly that way. 

***
# Faces of Bodegas (NPC Token/Actor Avatars) & Vendor Token Binding

So you wanna give your Bodega some flavor? That's Preem Choom. Here's how you do it!

1. Under Faces of Bodegas (NPC Token/Actor Avatars) drag a token from your Actors in World or Compendium (if they have a ledger on character sheet they need to be in world). This Overrides all images used when opening a Bodega, this is the face that will be used on the Player UI when they open the Bodega. The pixels are 144x144, big enough for 1440p and 4k browsers to see the images. An image will load to show it's there
2. Actor-wide Vendor - Used for linking Bodegas to Actors. This is if you have a Bodega chain that you just use a Tokenizer resolver for a Token randomizer or if your Bodega is mobile and your NPC isn't linked to Actor. An image will load to show it's there
3. Specific Token Override - Used for linking Bodegas to Actors. Use this if using a Night Market or something on-scene only. Find your Choom on scene click the token you wish to represent, then click 'Bind Selected Token'. An image will load to show it's there


***

# Buybacks / Ledgers

So you created your Preem Bodega and named it and gave it some flavor with some NPC representation! Well...they need eb now. Otherwise they won't be able to buy or sell squat to your players!

1. Create a Container in world, Name it your Bodega for easier tracking, give it some eb if you wish on the ledger on the container character sheet. Or use a Player if you desire.
2. Drop the Container or Player into the Ledger (Container/Player). An image will load to show it's there.
3. The Vendor Purse needs to match the Container / Player Ledger. Insert the same amount (_a known bug on my behalf I'm working on, this was my fix_)
4. If you have any preferred Players with discounts drop in the Preferred Customer Discounts area (this is on a per bodega basis and does not override or stack Fixer discounts).
5. Enable any buybacks of Ammo, Armor, Gear, etc at the appropriate percentiles you wish that Bodega to buyback at.

***

# Static Bodega

What is a Static Bodega? It means your inventory never changes. A year can pass by in-game and your bodega inventory will not change unless your players shop there and change the inventory. Unless you selected the unlimited function...buy..why would you...you monster!!!

1. The search feature you can verify it exists...but the enter to add feature busted at some point. Give me time to fix it.
2. Drag and drop what you want in the shop!

***

# Dynamic Bodega

Okay, Static is neat and all, but let's cut to the chase, this is what makes this module shine! This module has a dynamic inventory system! You can choose your NPC traffic cycles, your restock intervals and times and how many products get restocked and the quantity! What's even better is if you have rolltables or the compendium packs all listed out the way you want. You can have truly a lovely selection that rotates without you ever having to think about it in game!

1. Enable Dynamic Inventory
2. Choose your Stock list, if curated drag and drop everything you'll ever want to appear at this bodega in the Curated Item Search below
3. Products Min/Max - self explanatory, this is the minimum products that will be on your store shelf and the maximum. The QTY is up to you Choom, scarcity makes gameplay more fun!
4. NPC customer traffic - Enable, This is random, you set the intervals but can your players beat the NPCs from clearing out the store shelves before they get restocked?
5. Daily Restock - Enable, This is self-explanatory, rotate means change inventory, refill means keep same inventory but refill shelves. 
6. Click the 'Generate Stock' Button
7. If you find yourself wanting the Bodega to be emptier before your players shop, just click the 'Run Customer Cycle' Button
8. If you find your shelves are TOO empty just hit restock now with the current inventory.

***
## Above All SAVE before closing your newly saved Bodega!