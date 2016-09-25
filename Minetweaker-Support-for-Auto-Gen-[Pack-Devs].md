
**IMPORTANT INFORMATION:  
Any BASE Scripts >NEEDS< to be placed in:  
"Minecraft Instance/config/B.A.S.E/scripts folder, not the normal MT scripts"**

We currently support the ability to Automatically Generate New Materials like;  
Ores, Nuggets, Ingots, Storage Blocks, Gears, Dusts & Plates. 

[See Picture Below]
![](http://www.blamejared.com/content/2016-09-08_23-57-36.png)

By default we ship with a few basic materials already included to auto-gen in the mod. [Hardcoded, Will Have Config]  
But in-case a pack maker would like to add more materials we do offer a simple way to implement custom materials through Minetweaker, the syntax is broken down into 5 parts.  
name, meta int, colour, hasEffect & types.  

**name:** Being the Material name; "Stone", "Wood", "Vibranium", "Unobtainium", "Doughnutium", etc
**Meta Int:** Accepts a Int Number - **MUST BE OVER 15**  
**colour:** Being the Int-Color for the material at hand, Our auto-gen system works of a base grey-scale texture that we color using a Int-Color.   
**hasEffect:** Uses a true/false boolean - This applies a Enchanted-Book Kind of a Texture Effect to the specified material and types.  
**types:** Types is simply what generic types you want the material to generate as.  
**[Valid Types]:** ORE, NUGGET, INGOT, BLOCK, DUST, GEAR, PLATE

**Example:**  
mods.base.Materials.add("Doughnutium", 33, 11636084, true, ["ORE", "NUGGET", "INGOT", "BLOCK", "DUST"]);

This would generate Glowing-looking Doughnutium Ore, Nugget, Ingot, Block & Dust.  
 
With this as it's Color:   
![](http://i.imgur.com/cbOp2qR.png)  
[See "How to get an Int color" for More Information]