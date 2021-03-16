In order to better facilitate resource pack support, the following is a ToDo list and notes on my current progress regarding model changes & fixes needed. There may be more needed, 

### **:: Texture Specific Issues ::**
- [x] **Fix Liquid Animation Problems:** Rabbit Hutch, Concrete Mixer, Chicken Farmer - The only hut blocks with non-broken liquid are the Shepherd's Hut and Citizen Hut. I wonder what broke them? Either way, fix.
- [x] **Book & Scroll Textures:** Standardize the texture maps for books and scrolls used on huts such as the Library, School, University & Tavern

### **:: Model Rework ::** Blocks without notes simply need their textures adjusted for vanilla.
#### Completed
- [x] **Citizen Hut Block** - Replace textured tablecloth with 3D cloth, adjust table shape.
- [x] **Restaurant Hut Block** - Adjust to use cauldron textures, rework front shape slightly in order to use animated Vanilla flame texture.
- [x] **Bakery Hut Block** - Adjust texture mapping in order to use vanilla textures. Fix z-fighting on lid.
- [x] **Fishermen Hut Block** - Rework shape to be less square, 3D-ize the fish.
- [x] **Blacksmith Hut Block** - Use vanilla Anvil textures.
- [x] **Composter Hut Block** - Fix the broken texture mappings on the top portion.
- [x] **Composter Barrels** - Replace compost texture with vanilla
- [x] **Mystical Site Block** - De-flatten table shape. Adjust to use vanilla textures.
- [x] **Apiary Hut Block** - Various tweaks to the shape. Adjust textures. Fix some small model issues.
- [x] **Tavern & Barrel Blocks** - Fix z-fighting issue on hoops.
- [x] **University Hut Block**
- [x] **Chicken Herder Hut Block** - Changed chicken to use the vanilla chicken instead of a 40x40 (wth?!) copy of the texture, change grass to hay
- [x] **School Hut Block** - Also adjusted the books to use fewer elements.
- [x] **Library Hut Block** - General rework of the model. My old one was quite bland.
- [x] **Archery Hut Block** - Bows are severely broken using a resource pack. The arrows also have some small problems. May need to re-work the model in a major way to account for this. Bows are not stored strung, anyway. It ruins the string.
- - Potential Adjustments - perhaps using a stick and string for an unstrung bow? Adjust to use the vanilla Target texture, add a quiver shape to replace arrows?
- [x] **Fletcher's Hut Block** - Same issue as above.
- [x] **Glassblower Hut Block**
- [x] **Sawmill Hut Block**
- [x] **Warehouse Hut Block**
- [x] **Flower Shop Block**
- [x] **Mechanics Hut Block**
- [x] **Racks** - blocks to vanilla textures
- [x] **Concrete Mixer Hut Block**
- [x] **Farm Hut Block** - The pitchfork and the hoe are broken with resource packs.
- [x] **Rabbit's Hut Block** - The carrots need to use the item texture and not be modeled. Broken in resource packs. Chest texture mapping needs fixed, the lid is backwards.
- [x] **Shepherd Hut Block** - Adjusted shears
- [x] **Swineherd** - ?? The chest lid texture mapping is also backwards on this.
- [x] **Forester Hut Block** - The axe is broken with resource packs.

#### In Progress
- [ ] **Mine Hut Block** - Make Drawers 3D, fix gold & quartz textures, fix floating mine sign.
- [ ] **Builder Hut Block** - Adjust textures, rework shape.
- [ ] **Enchanters Tower Block** - Use vanilla enchanter texture over the cloth, perhaps?
- [ ] **Hospital Hut Block** - The hospital is very similar to the enchanters block. May tweak.

#### Potential Changes
These may or may not happen, as these models are fine, just notes for myself (Imri)
- [ ] **Stash & Postbox** - These may be too modern in style, may simply change for personal packs, however.
- [ ] **Plantation Hut Block** - the sugar cane texture mapping is ~~slightly~~ **extremely** broken in ~~some~~ *most* packs. May need to fix.

### Blockstates
Blockstates can be used to vary the textures on blocks. I may go over the blocks listed below, after the main fixes are complete, and add a few random variations. Most hut blocks aren't used enough in a single colony to make this worthwhile.

- Racks: Vary the blocks displayed
- Citizen Hut: Vary the flower and mug/pot colors