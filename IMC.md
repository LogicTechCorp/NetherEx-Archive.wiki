NetherEx allows you to integrate your mod through IMCs. This page contains the supported IMCs and how to use them.

###All IMCs must be sent before the FMLInitializationEvent is complete.

##Getting a biome
```
//Create the NBT for the IMC
NBTTagCompound compound = new NBTTagCompound();
compound.setString("BiomeName", "hell"); 

//The value must be the name the biome is registered with
//It is the biome's name lowercased
//If the biome's name is more than one word separate the words using an underscore

//Send the IMC to NetherEx
FMLInterModComms.sendMessage("nex", "getBiomeId", compound);

//During the FMLInterModComms.IMCEvent, read the IMC NetherEx sent to your mod
@Mod.EventHandler
public void handleIMC(FMLInterModComms.IMCEvent event)
{
    for(FMLInterModComms.IMCMessage message : event.getMessages())
    {
        if(message.key.equals("biomeId"))
        {
            readBiomeId(message);
        }
    }
}

private static Biome readBiomeId(FMLInterModComms.IMCMessage message)
{
    NBTTagCompound compound = message.getNBTValue();
    int biomeId = compound.getInteger("BiomeId");
    return Biome.getBiome(biomeId);
}
```

##Adding a biome
```
//Create your biome
Biome myBiome = new Biome(new BiomeProperties("My Biome"));
myBiome.setRegistryName(new ResourceLocation(myModId, myBiomeName));

//Register your biome using GameRegistry::register or using the RegistryEvent.Register<Biome> event

//Get the biome id
int biomeId = Biome.getIdForBiome(myBiome);

//Get the blockstate id of the block you want to use as the biome's ocean block (OPTIONAL)
//It will be set to Lava by default

int stateId = Block.getStateId(myBlockState);

//Create the NBT for the IMC
NBTTagCompound compound = new NBTTagCompound();
compound.setInteger("BiomeId", biomeId);
compound.setInteger("BiomeWeight", biomeWeight);

//If you want to change the biome's ocean block
compound.setInteger("BlockStateId", stateId);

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

##Modifying a biome's weight
```
//Create the NBT for the IMC
NBTTagCompound compound = new NBTTagCompound();
compound.setInteger("BiomeId", biomeId);
compound.setInteger("BiomeWeight", biomeWeight);

//Send the IMC to NetherEx
FMLInterModComms.sendMessage("nex", "addBiome", compound);

//This will modify the biomes's weight by adding the weight, you sent, to the previous weight
//E.g. 10 + 20 = 30 or 10 + -5 = 5
```