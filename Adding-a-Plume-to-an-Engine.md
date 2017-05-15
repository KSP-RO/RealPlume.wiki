## Generic Configs
There are two benefits to using the generic configs.  First, it's a lot less work to add a plume to an engine, only having to specify a few parameters to adjust the plume to fit the engine.  Second, if we discover an inaccuracy in one of the plumes, the fix can be applied to every plume in the set by changing one config, rather than combing every engine config for the fix.

### Step 1 - Select your engine
If you don't know what the engine is titled in its part file, add a `.cfg` file in your GameData directory with the following text in it:  

    @PART[*]:FINAL
    {
        title = #$name$
    }

This will replace the in-game title of the engine with the title used in the part file.  Conveniently, it also sorts the parts in-game in alphabetical order.

### Step 2 - Select a Prefabbed Plume
In general, you should select a plume based on the fuel your engine uses, and the atmospheric condition in which the engine is to be used.  For our example, we're going to configure the LR-79 (Which uses the stock MainSail part as a basis).  It's a first-stage engine, and the particular config we'll be working with uses Kerosene and Liquid Oxygen, so we'll be using the **Kerolox-Lower** prefab config.

**Some guidelines to selecting a good plume to use, if you're not using RealFuels:**
* Kerolox - High Thrust, low efficiency
* Hydrolox - Low Thrust, High efficiency
* Hypergolic - High Thrust, low efficiency, long storage time
* NTR - Nuclear Thermal Rocket (like the NERVA)
* Lower - First stage engines, optimized for 1 atmosphere
* Upper - Upper stage engines, optimized for upper atmosphere and vacuum
* OMS - Lander and maneuvering engines, optimized for vacuum
* Vernier - Small attitude engines for launch vehicles
* Hall - Ring-shaped ion thruster
* Gridded - Filled in circle-shaped ion thruster

[Have a look at this page for the currently available prefab plumes.](https://github.com/KSP-RO/RealPlume/wiki/PreFabbed-Plumes-and-Screenshots)

### Step 3 - Add the Plume to the Part
This part is pretty easy.  Add a config to the `GameData/RealismOverhaul/SmokeScreen_EffectCfgs/` directory (preferrably in a sub-directory named after the mod you're working with).  Here's what we're adding for the LR-79 - contained in `liquidengine1-2.cfg` (retarget for your part name instead of liquidEngine1-2, and mention what the engine actually is, as shown):

Do note that all fields with letters (not numbers) are case sensitive, this includes the name, and transformName at present.

For Realism Overhaul:
```
@PART[liquidEngine1-2]:FOR[RealPlume]:NEEDS[SmokeScreen] //H-1/RS-27
{
    PLUME
    {
        name = Kerolox-Lower            //pre-fabbed plume you want
        transformName = thrustTransform //which transform to attach the plume
        localRotation = 0,0,0           //Optional - Any rotation needed
        localPosition = 0,0,0           //Any offset needed
        //flare|plumePosition are optional, and conflict with localPosition.
      //flarePosition = 0,0,1         //If localPosition is insufficient
      //plumePosition = 0,0,2         //Specify flare and plume positions separately.
        //Only specify one of these
        fixedScale = 1                  //Size adjustment to resize to engine
        energy = 1                      //Adjust length of plume
        speed = 1                       //Adjust speed to fit resize, 
                                        //generally close to 1:1 with scale.
    }
    @MODULE[ModuleEngines*]
    {
        @name = ModuleEnginesRF
    }
    @MODULE[ModuleEngineConfigs]
    {
        %type = ModuleEnginesRF
        @CONFIG,*   //Add the effect to every engine config
        {
            %powerEffectName = Kerolox-Lower
        }
    }
}
```
For Stock:
```
@PART[liquidEngine1-2]:FOR[RealPlume]:NEEDS[SmokeScreen] //H-1/RS-27
{
    PLUME
    {
        name = Kerolox-Lower            //pre-fabbed plume you want
        transformName = thrustTransform //which transform to attach the plume
        localRotation = 0,0,0           //Optional - Any rotation needed
        localPosition = 0,0,0           //Any offset needed
        fixedScale = 1                  //Size adjustment to resize to engine
        energy = 1                      //Adjust length of plume
        speed = 1                       //Adjust speed to fit resize, 
                                        //generally close to 1:1 with scale.
    }
    @MODULE[ModuleEngines*]
    {
        @name = ModuleEnginesFX
        %powerEffectName = Kerolox-Lower
    }
}
```
Alternately, you can add multiple `PLUME` blocks if the different `ModuleEngineConfigs` CONFIGs use different fuels, or are designed for different stages / atmospheric conditions.  To do this, call out the different plumes like so:  

        @MODULE[ModuleEngineConfigs]
        {
            %type = ModuleEnginesRF
            @CONFIG[F-1A]
            {
                %powerEffectName = Kerolox-Lower
            }
            @CONFIG[RS-25D]
            {
                %powerEffectName = Hydrolox-Lower
            }
        }

Finally, double check in the original part file for the transformName.  Nearly always called out as `thrustVectorTransformName = thrustTransform`, but there are exceptions often enough to warrant the double-check.  The `thrustVectorTransformName` always resides in the `ModuleEngines`, `ModuleEnginesFX`, or `ModuleEnginesRF` node, and it references the title given to the thrust vector in the part's game model.

A nice easy way to find out exactly what it's called is to open ModuleManager's `ModuleManager.ConfigCache` in a text editor and search for your part's name in that file.

### Step 4 - Tweak the plume to match the Part
Once you have your part set up with a config, it's time to go in-game and see our handiwork (and size the plume to match the part).  Your setup in-game should look something like this (I normally do the plume configs at night, since they're easiest to see against the black sky, but screenshots look a little better during the day):  
![Plume Tweaking Setup](http://i.imgur.com/e7dloc7.png)
The SmokeScreen window is brought up from Blizzy's toolbar, there are generally a few different effects in play, all use the same size scale:  
![Plume|Flare Alignment image](http://i.imgur.com/yhI0p41.jpg)
* `plume` - The actual plume.  Check this one second, it should line up nicely with the flare effect.  Not all engines have flares, in which case check this first.
* `flare` - A small spout in the nozzle to represent the high-pressure gas present there.  I recommend positioning and sizing this effect, then copying the size / position to the plume config.  The prefabs are designed to line up most of the time.  Definitely try to size and position it so that the flare is mostly inside the nozzle.
* `slag` - An SRB effect, to represent still-burning bits of solid rocket particulate that are expelled with the flames.
* `smoke` - The smoke effect for the plume.  Not all engines produce visible smoke.  

If your effects don't show up here, see the **Troubleshooting** section at the end.

As suggested, we're sizing the `flare` effect.  Click Open Config Editor to open the text window where we can tweak the config in-game, Click Import to import the pre-fabbed config.  You'll notice that all the parameters we set above are listed at the top of the config.  You'll also notice the huge list of parameters that have already been fine-tuned in the pre-fab config.  Aren't you glad you don't have to tweak those?  There are several parameters we can set to adjust the plume to the engine:
* `localRotation = x,y,z` - Optional. More often than not, you don't need to touch this parameter.  This rotates the effect.  Set x,y,z as a unit vector in the direction you want the plume to point.
* `localPosition = x,y,z` - Where to place the starting point of the plume.  Adjust this first.  You most likely want to adjust the z parameter, Positive is in the direction of thrust.
* `fixedScale = F` - How big the effect should be, it's multiplicative. 1 is no change.
* `energy = E` - How long the plume particles should last, also multiplicative. 1 is no change.
* `speed = S` - How fast the particles should move, also multiplicative.  1 is no change.

Everything past this should be ignored, unless you want to copy the config and make your own.  Let's see what we're dealing with for this config.  Set Atmo Density to 1, and Power(Throttle) to 1 (you may have to turn on manual inputs here)
![Plume-Tweaks-initial](http://i.imgur.com/yTWCk1k.png)
Right off the bat, it looks like the scale is slightly too big, and we're a bit too low.  Setting:

    localPosition = 0,0,1.85
    fixedScale = 0.75

Lines it up a bit better:
![Plume-Tweaks-Better](http://i.imgur.com/rnIf3pC.png)
If you want, you can drag the Atmo Density slider to make sure it stays lined up as the plume expands in lower density atmospheres.  All plumes should be designed so that if it's lined up at sea level, it'll stay aligned at other pressures as well.
If you get something like this at lower AtmoDensity:
![Plume-Tweaks-Too-Slow](http://i.imgur.com/uWWq2dR.png)
It means your plume is moving too slowly for the expansion, you should adjust your `speed` parameter slightly larger.  Alternately, if your plume is too stretched, like this:
![Plume-Tweaks-Too-Fast](http://i.imgur.com/ZpHPeAX.png)
It might be a good idea to reduce the `speed` parameter. Finally, if your plume is a little short, or a little long, adjust the `energy` parameter to match.

### Step 5 - Saving Your Tweaks
The final step is to save your adjustments into the config file.  Go back to the config we created earlier, and add the new values in.

`liquidengine1-2.cfg`:

    @PART[liquidEngine1-2]:FOR[RealPlume]:NEEDS[SmokeScreen] //H-1/RS-27
    {
        PLUME
        {
            name = Kerolox-Lower            //pre-fabbed plume you want
            transformName = thrustTransform //which transform to attach the plume
            localRotation = 0,0,0           //Optional - Any rotation needed
            localPosition = 0,0,1.85        //Any offset needed
            fixedScale = 0.75               //Size adjustment to resize to engine
            energy = 1                      //Adjust length of plume
            speed = 1                       //Adjust speed to fit resize, 
                                            //generally close to 1:1 with scale.
        }
        @MODULE[ModuleEngines*]
        {
            @name = ModuleEnginesRF
        }
        @MODULE[ModuleEngineConfigs]
        {
            %type = ModuleEnginesRF
            @CONFIG,*   //Add the effect to every engine config
            {
                %powerEffectName = Kerolox-Lower
            }
        }
    }

And save your config! That's it, you're done! You don't need to tweak any of the other effects, since the same scaling is applied to them.

Happy Plume Configuring!

## Full Configs
[SmokeScreen thread is a great starting point.](http://forum.kerbalspaceprogram.com/threads/71630)  It's likely I'll just provide screenshots to Sarbian and direct you there forever.

## Troubleshooting
In creating these configs, I've run into a few issues with easy solutions.
### I edited the config file, and use the alt+f11 ModuleManager Reload, now no particles show up.
Don't know why this happens, but it does sometimes.  I suspect the particles got unloaded out of RAM somehow.  Relaunch the game, and it'll be resolved.

### My effects aren't showing up at all.
Most often, this is due to a misnamed `transformName`.  Check the part config in the `ModuleManager.ConfigCache` to make sure you have the correct one.  Also can be due to not adding the %powerEffectName to your current engine config, make sure you added that correctly:

        @MODULE[ModuleEngines*]
        {
            @name = ModuleEnginesRF
        }
        @MODULE[ModuleEngineConfigs]
        {
            %type = ModuleEnginesRF
            @CONFIG[RD-180]   //Add the effect to every engine config
            {
                %powerEffectName = Kerolox-Lower
            }
        }

If all that fails, it could be because of a typo in the generic pre-fabbed effect itself. This is relatively unlikely, since it'd affect a great many other parts.  Check in on the [RealismOverhaul IRC channel](http://webchat.esper.net/?channels=RO) and see if this is the case so we can fix it.

### The plume and flare effects still don't line up quite right.
Sometimes, for oddly shaped nozzles or for some size scales, you still don't get the plume to look exactly how you want.  If you want, you can tweak parameters after the fact like so:
```
@PART[partname]:FOR[zzRealPlume]
{
    @EFFECTS
    {
        @Solid-Lower
        {
            @MODEL_MULTI_PARTICLE_PERSIST[flare]
            {
                @localPosition = 0,0,-10
                @fixedScale = 200
                %offset = 199
            }
        }
    }
}
```
### The engine doesn't sound right!
Each prefab plume config has its own set of sounds, and RealPlume is smart enough to only apply one set of sounds to a part (since that can't be swapped out by `ModuleEngineConfigs`).  RealPlume will apply the first sound set in alphabetical order (IE, if you have one Hydrolox config, and one Kerolox config, the Hydrolox sounds will be applied, and the Kerolox sounds ignored).  If you supply your own sounds in an EFFECTS node, RealPlume will use your sounds instead and ignore its own.

Note that this only applies for `engage`, `disengage`, and `flameout`.  The running sound is part of the particular plume config, and will need to be overwritten in a `:FINAL` ModuleManager node if you want to change the prefab sound.

### The Plume doesn't look right, RABBLE RABBLE RABBLE!
That's exactly why we created this generic plume process, if there are tweaks to a generic plume's appearance that you think should be made, make 'em, and submit it as a pull request.  We'll be happy to have it!

## Description of ModuleManager Passes for RealPlume
`:BEFORE[RealPlume]` - Not all that special. Anything that needs to do things before PLUME nodes.  
`:FOR[RealPlume]` - Apply your PLUME nodes here  
`:AFTER[RealPlume]` - EFFECTS Remover pass goes here, this should remove all previously existing EFFECTS nodes on parts with new PLUME nodes.  
`:BEFORE[zRealPlume]` - Nothing special here.  
`:FOR[zRealPlume]` - Catchall plume configs go here in Realism Overhaul, anything without an EFFECTS node here gets a nice generic plume.  
`:AFTER[zRealPlume]` - PLUME nodes are expanded via ModuleManager here, this is where the actual EFFECTS configs are added.  
`:BEFORE[zzRealPlume]` - Nothing special here.  
`:FOR[zzRealPlume]` - Adjust the EFFECTS nodes here.   
`:AFTER[zzRealPlume]` - Nothing special here.  