NetherEx allows you to integrate your mod through IMCs. This page contains the supported IMCs and how to use them.

###All IMCs must be sent during preinit.

##Adding a biome
```
//Create your biome
Biome myBiome = new Biome(new BiomeProperties("My Biome"));
GameRegistry.register(myBiome);

//Create the NBT for the IMC
NBTTagCompound compound = new NBTTagCompound();
compound.setInteger("BiomeId", id);
compound.setInteger("BiomeWeight", weight);

//Send the IMC to NetherEx
FMLInterModComms.sendMessage("nex", "addBiome", compound);
```

##Removing a biome
```
//Create the NBT for the IMC
NBTTagCompound compound = new NBTTagCompound();
compound.setInteger("BiomeId", id);

//Send the IMC to NetherEx
FMLInterModComms.sendMessage("nex", "removeBiome", compound);
```