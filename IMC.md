NetherEx allows you to integrate your mod through IMCs. This page contains the supported IMCs and how to use them.

###All of the following IMCs must be sent during preinit.

##Getting a biome
```
//Create the NBT for the IMC
NBTTagCompound compound = new NBTTagCompound();
compound.setString("BiomeName", "hell"); 
//The value must be the name the biome is registered with. e.g. register("hell", 10); This is found in the Biome's class.

//Send the IMC to NetherEx
FMLInterModComms.sendMessage("nex", "getBiomeId", compound);

//During the FMLInitilizationEvent, read the IMC NetherEx sent to your mod
for(FMLInterModComms.IMCMessage message : FMLInterModComms.fetchRuntimeMessages(YOUR_MOD_INSTANCE))
{
    if(message.key.equals("biomeId"))
    {
        readBiomeId(message);
    }
}

private static Biome readBiomeId(FMLInterModComms.IMCMessage message)
{
    NBTTagCompound compound = message.getNBTValue();
    int biomeId = compound.getInteger("BiomeId");
    return Biome.getBiome(biomeId);
}
```

###All of the following IMCs must be sent during init.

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