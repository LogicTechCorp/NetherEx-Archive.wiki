NetherEx allows you to integrate your mod through IMCs. This page contains the supported IMCs and how to use them.

###All IMCs must be sent during preinit.

##Adding a biome
```
//Create your biome
Biome myBiome = new Biome(new BiomeProperties("My Biome"));
GameRegistry.register(myBiome);

//Get the biome id
int biomeId = Biome.getIdForBiome(myBiome);

//Create the NBT for the IMC
NBTTagCompound compound = new NBTTagCompound();
compound.setInteger("BiomeId", biomeId);
compound.setInteger("BiomeWeight", biomeWeight);

//Send the IMC to NetherEx
FMLInterModComms.sendMessage("nex", "addBiome", compound);
```

##Removing a biome
```
//Get the biome id
int biomeId = Biome.getIdForBiome(biomeToRemove);

//Create the NBT for the IMC
NBTTagCompound compound = new NBTTagCompound();
compound.setInteger("BiomeId", biomeId);

//Send the IMC to NetherEx
FMLInterModComms.sendMessage("nex", "removeBiome", compound);
```