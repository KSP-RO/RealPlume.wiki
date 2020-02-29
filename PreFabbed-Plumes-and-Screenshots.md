# PreFabbed Plumes and Screenshots  
This page contains a list of the currently available plumes, by the name to call out in your part config.    
## List of Prefabs 

### New Plumes added since V12.0.0
* Cryogenic_Lower_Ablative_CE
* Cryogenic_LowerSSME_CE
* Cryogenic_LowerRed_CE
* Cryogenic_VernierOrange
* Hydrolox_LowerBlaze
* Hydrolox_UpperBlue
* Hypergolic_LowerOrangeShock
* Hypergolic_LowerRed
* Hypergolic_UpperOrange
* Hypergolic_UpperRed
* Hypergolic_UpperWhite
* Kerolox_LowerBlaze
* Kerolox_LowerIbis
* Kerolox_UpperEagle
* Nuclear_GasCore_LH2
* Nuclear_GasCore_Open_LH2
* Nuclear_SolidCore_LH2
* Nuclear_SolidCore_LOX

### Legacy Plumes 
* Alcolox-Lower-A6
* Ammonialox
* Cryogenic-UpperLower-125
* Cryogenic-UpperLower-25
* Cryogenic-UpperLower-375
* Hydrogen-NTR 
* Hydrogen-NTR-HighTemp
* Hydrolox-Lower  
* Hydrolox-Upper
* Hydynelox-A7
* Hypergolic-Apollo-SM
* Hypergolic-Lower  
* Hypergolic-Upper  
* Hypergolic-OMS-Red  
* Hypergolic-OMS-White
* Hypergolic-OMS-Grey
* Hypergolic-Vernier
* Ion-Argon-Gridded
* Ion-Krypton-Gridded
* Ion-Krypton-Hall
* Ion-Xenon-Gridded
* Ion-Xenon-Hall
* Kerolox-Lower 
* Kerolox-Lower-F1 
* Kerolox-Upper
* Kerolox-Vernier
* Solid-Lower  
* Solid-Upper  
* Solid-Sepmotor  
* Solid-Vacuum
* Turbofan
* Turbojet

## Screenshots and Configs

This section contains some preview screenshots and sample configs. Note that ALL plumes have some global adjustment parameters ``emissionMult``,``alphaMult`` and ``saturationMult``. If not specified ``emissionMult`` defaults to a value of 0.5, ``alphaMult`` and ``saturationMult`` default to a value of 1.

``emissionMult``: Controls the number of particles being emitted by the plume. Lowering can make the plume look thinner but going too low can make the plume looks strange and not contiguous.

``alphaMult``: is a newly added alternative. It controls the alpha transparency of the plume particles. Can be used to make plumes look thinner or stronger. Recommend making use of this with multi nozzle engine clusters so that the plume looks discrete and not a big blown out blob.

``saturationMult``: Use to control the plume saturation. Some plumes will have ``saturationMult`` curves within the prefab but ``saturationMult`` within the ``PLUME`` node will control saturation globally.

Note that many of the new plumes added in v12.0.0 onwards may have new parameters to control individual plume effects such as ``corePosition`` ``fumePosition`` ``blazeScale`` and so on. Its always a good idea to refer to the sample configs below.



</p>
</details>

***

* Cryogenic_UpperBlue
A Subtle and thin vacuum Hydrolox plume for vacuum engines like the RL-10.

```
 PLUME
    {
        name = Cryogenic_UpperBlue_CE
        transformName = J-2X-ThrustTransform
	emissionMult = 1
        energy = 2.5
        speed = 1
	alphaMult = 1

	plumePosition = 0,0,2.1
	plumeScale = 0.8
	plume2Scale = 2
	
	corePosition = 0,0,2.1
	coreScale = 1.7

    }
```

![](https://i.imgur.com/6Q5IBsyl.png)


* A More Energetic looking Cryogenic_UpperBlue, This requires More advanced editing.
```
@PART[SSTU-SC-ENG-J-2X]:NEEDS[RealPlume]:BEFORE[RealPlume]
{
    PLUME
    {
        name = Cryogenic_UpperBlue_CE
        transformName = J-2X-ThrustTransform
	emissionMult = 3
        energy = 2.5
        speed = 1
	alphaMult = 2

	plumePosition = 0,0,2.1
	plumeScale = 0.8
	plume2Scale = 2
	
	corePosition = 0,0,2.1
	coreScale = 1.7

    }
	@MODULE[ModuleEngines*]
	{
        	%powerEffectName = Cryogenic_UpperBlue_CE
	}
}
```
* Part 2 of code
```
{
	@EFFECTS
    	{
        	@Cryogenic_UpperBlue_CE
        	{
			@MODEL_MULTI_SHURIKEN_PERSIST[Cryogenic_UpperBlue_CE-core]
			{
				%sizeClamp = 99
				%emissionMult = 2
				%alphaMult = 2
			}
			@MODEL_MULTI_SHURIKEN_PERSIST[Cryogenic_UpperBlue_CE-plume]
			{
				%sizeClamp = 99
				%emissionMult = 1.5
				%alphaMult = 4
			}
			@MODEL_MULTI_SHURIKEN_PERSIST[Cryogenic_UpperBlue_CE-plume2]
			{
				%sizeClamp = 99
				%alphaMult = 4
				%emissionMult = 2
			}
		}
	}
}
```
![](https://i.imgur.com/mneQf6g.png)![](https://i.imgur.com/uPeIFZs.png)

***

* Cryogenic_LowerAblative_CE

![](https://i.imgur.com/HmsTBLG.png)

Based on the RS68, this is suitable for a hydrolox booster engine with an ablative nozzle.
```
      PLUME
      {
      name = Cryogenic_LowerAblative_CE
      transformName = thrustTransform
      localRotation = 0,0,0
      localPosition = 0,0,0

      speed = 1
      energy = 1
      emissionMult = 1

      flarePosition = 0,0,0
      flareScale = 1

      corePosition = 0,0,0
      coreScale = 1

      plumePosition = 0,-0.2,0
      plumeScale = 1

      }
```

***

* Cryogenic_LowerSSME_CE

A very thin and whispy plume suitable for a very clean burning engine with a very transparent plume. No flare effect so best used if the engine has a nice emmisive on the inside of the engine bell.

![](https://i.imgur.com/2xxCJ9J.png)![](https://i.imgur.com/fOHWHYd.png)![](https://i.imgur.com/f7DkTEB.png)

```
      PLUME
      {
      name = Cryogenic_LowerSSME_CE
      transformName = thrustTransform
      localRotation = 0,0,0
      localPosition = 0,0,0

      speed = 1
      energy = 1
      emissionMult = 1

      shockPosition = 0,0,0.3
      shockScale = 0.4

      plumePosition = 0,0,0
      plumeScale = 1.2

      plume2Scale = 0.6
      }
```

***

* Cryogenic_LowerRed_CE

![](https://i.imgur.com/GoZw6xp.png)![](https://i.imgur.com/jL1qkEf.png)![](https://i.imgur.com/mDjjden.png)

Another very thin Cryogenic booster engine, this is slightly stronger than the SSME one. The red colour implies a slightly more Oxidiser rich mixture. Dual shock cones fade out one after the other.

```
      PLUME
      {
      name = Cryogenic_LowerRed_CE
      transformName = thrustTransform
      localRotation = 0,0,0
      localPosition = 0,0,0

      speed = 1
      energy = 1
      emissionMult = 1

      corePosition = 0,0,0
      coreScale = 0.4

      plumePosition = 0,0,0.2
      plumeScale = 0.8

      plume2Scale = 0.6
      }
```

***

* Cryogenic_VernierOrange

![](https://i.imgur.com/TVVEhOV.png)![](https://i.imgur.com/qMouFHp.png)![](https://i.imgur.com/fLgTmsw.png)

A wispy, orange plume, for Hydrolox turbopump exhaust or verniers

```
     PLUME
     {
        name = Cryogenic_VernierOrange
        transformName = thrustTransform
        localRotation = 0,0,0 
        localPosition = 0,0,0 
        energy = 1
        speed = 1
	emissionMult = 0.5	

        plumePosition = 0,0,1
	plumeScale = 0.7
	
    }
```

***

* Hydrolox_LowerBlaze

![](https://i.imgur.com/4oMfHBA.png)![](https://i.imgur.com/tzBcf0s.png)

```
			PLUME
			{
			name = Hydrolox_LowerBlaze
			transformName = thrustTransform
			localRotation = 0,0,0
			localPosition = 0,0,0
			energy = 1
			speed = 1
			emissionMult = 0.5

			flarePosition = 0,0,1
			flareScale = 0.5

			fumePosition = 0,0,2
			fumeScale = 2.2

			plumePosition = 0,0,2
			plumeScale = 1.8

			shockconePosition = 0,0,2.5
			shockconeScale = 1.5

			blazePosition = 0,0,1
			blazeScale = 1.8


			}
```

***

* Hydrolox_UpperBlue

![](https://i.imgur.com/d6SKTfE.png)![](https://i.imgur.com/mPw9iy0.png)

```
			PLUME
			{
			name = Hydrolox_UpperBlue
			transformName = thrustTransform
			localRotation = 0,0,0
			localPosition = 0,0,0
			energy = 1
			speed = 1
			emissionMult = 0.5

			flarePosition = 0,0,-0.2745
			flareScale = 0.32746

			fumePosition = 0,0,0.8169
			fumeScale = 1.6373

			streamPosition = 0,0,0.38
			streamScale = 1.5282

			shockconePosition = 0,0,2.7817
			shockconeScale = 1.0915


			}
```

***

* Hypergolic_LowerOrangeShock

![](https://i.imgur.com/9eCmqzb.png)![](https://i.imgur.com/F06fL3w.png)

A very complex hypergolic plume, with multiple shock cones that fade out with altitude. Good for large hypergolic boosters.

```
			PLUME
			{
			name = Hypergolic_LowerOrangeShock
			transformName = thrustTransform
			localRotation = 0,0,0
			localPosition = 0,0,0.39
                        fixedScale = 1.56
			energy = 1
			speed = 1
			emissionMult = 0.75

			flarePosition = 0,0,-0.39
			flareScale = 0.39
                        
                        plumePosition = 0,0,0.39
                        plumeScale = 1.95

			fumePosition = 0,0,0.78
			fumeScale = 2.34

			blazePosition = 0,0,1.5
			blazeScale = 1.95

			}
```

***

* Hypergolic_LowerRed

![](https://i.imgur.com/AU1SvO1.png)![](https://i.imgur.com/6xVDYPy.png)

A very complex hypergolic plume, with multiple shock cones that fade out with altitude. Good for large hypergolic boosters. This one has a more reddish-pinkish tint.
```
			PLUME
			{
			name = Hypergolic_LowerRed
			transformName = thrustTransform
			localRotation = 0,0,0
			localPosition = 0,0,0.39
                        fixedScale = 1.56
			energy = 1
			speed = 1
			emissionMult = 0.75

			flarePosition = 0,0,-0.39
			flareScale = 0.39
                        
                        plumePosition = 0,0,0.39
                        plumeScale = 1.95

			fumePosition = 0,0,0.78
			fumeScale = 2.34

			blazePosition = 0,0,1.5
			blazeScale = 1.95

			}
```

***

* Hypergolic_UpperOrange

![](https://i.imgur.com/dZmkC9l.png)![](https://i.imgur.com/qfOG4nZ.png)

An Orange plume for large hypergolic vacuum engines
```
			PLUME
			{
			name = Hypergolic_UpperOrange
			transformName = thrustTransform
			localRotation = 0,0,0
			localPosition = 0,0,0
			energy = 1
			speed = 1

			flarePosition = 0,0,-0.5
			flareScale = 0.37
                        
                        plumePosition = 0,0,0.321
                        plumeScale = 1.76

			fumePosition = 0,0,1.445
			fumeScale = 3.1

			}
```

***

* Hypergolic_UpperRed

![](https://i.imgur.com/joraOQE.png)![](https://i.imgur.com/8RQNOWN.png)

A Red plume for large hypergolic vacuum engines
```
			PLUME
			{
			name = Hypergolic_UpperRed
			transformName = thrustTransform
			localRotation = 0,0,0
			localPosition = 0,0,0
			energy = 1
			speed = 1

			flarePosition = 0,0,-0.08
			flareScale = 0.44
                        
                        fumePosition = 0,0,0.745
                        fumeScale = 3.1

			streamPosition = 0,0,0.451
			streamScale = 1.76

			}
```

***

* Hypergolic_UpperWhite

![](https://i.imgur.com/xGb9AZH.png)![](https://i.imgur.com/9425xY5.png)

```
    PLUME
    {
    name = Hypergolic_UpperWhite
    transformName = thrustTransform
    localRotation = 0,0,0
    localPosition = 0,0,0
    energy = 1
    speed = 1
    emissionMult = 0.5

    corePosition = 0,0,0
    coreScale = 2

    plumePosition = 0,0,0
    plumeScale = 1
    }
```

***

* Hypergolic_UpperYellow

![](https://i.imgur.com/96IOPZw.png)![](https://i.imgur.com/8PJamgL.png)

```
    PLUME
    {
    name = Hypergolic_UpperYellow
    transformName = thrustTransform
    localRotation = 0,0,0
    localPosition = 0,0,0
    energy = 1
    speed = 1

    flarePosition = 0,0,-0.07
    flareScale = 0.44

    fumePosition = 0,0,0.745
    fumeScale = 3.1

    streamPosition = 0,0,0.451
    streamScale = 1.76
    }
```

***

* Kerolox_LowerAlt

![](https://i.imgur.com/kcSnY8O.png)![](https://i.imgur.com/7xWLsUJ.png)

```
    PLUME
    {
    name = Kerolox_LowerAlt
    transformName = thrustTransform
    localRotation = 0,0,0
    localPosition = 0,0,0
    emissionMult = 1
    energy = 1
    speed = 1

    flarePosition = 0,0,-0.38
    flareScale = 0.1

    plumePosition = 0,0,0.4817
    plumeScale = 1.8

    flamePosition = 0,0,0.8
    flameScale = 1.9
    }
```

***

* Kerolox_LowerFlame

![](https://i.imgur.com/mPiBFDN.png)![](https://i.imgur.com/26TPDhW.png)

```
    PLUME
    {
    name = Kerolox_LowerFlame
    transformName = thrustTransform
    localRotation = 0,0,0
    localPosition = 0,0,0
    emissionMult = 1
    energy = 1
    speed = 1

    flarePosition = 0,0,-0.38
    flareScale = 0.1

    plumePosition = 0,0,0.4817
    plumeScale = 1.8

    flamePosition = 0,0,0.8
    flameScale = 1.9
    }
```

***

* Kerolox_TurboExhaust

![](https://i.imgur.com/ypAJbqv.png)![](https://i.imgur.com/aiVqKDE.png)

```
    PLUME
    {
    name = Kerolox_TurboExhaust
    transformName = thrustTransform
    localRotation = 0,0,0
    localPosition = 0,0,0
    energy = 1
    speed = 1

    plumePosition = 0,0,0
    plumeScale = 1

    fumePosition = 0,0,0
    fumeScale = 1

    }
```

***

* Nuclear_SolidCore_LH2

This is meant for Liquid Hydrogen powered nuclear engines with a solid core. It can be assumed that LiquidFuel engines like the stock NERV are inspired by LH2 nukes so its appropriate to use this for LF fueled nukes.

```
    PLUME
    {
        name = Nuclear_SolidCore_LH2
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,0

        energy = 1
        speed = 1
        emissionMult = 1

        corePosition = 0,0,0
        coreScale = 0.45

        plumePosition = 0,0,0
        plumeScale = 0.45
    }
```

***

* Nuclear_SolidCore_LOX

This is meant for Liquid hydrogen nukes that are Ox augmented using a solid reactor core. For instance the Kerbal Atomics Neptune in LOX mode.

```
PLUME
{
    name = Nuclear_SolidCore_LOX
    transformName = thrustTransform
    localRotation = 0,0,0
    localPosition = 0,0,0

    energy = 1
    speed = 1
    emissionMult = 1

    corePosition = 0,0,0
    coreScale = 0.4

    plumePosition = 0,0,0
    plumeScale = 0.4
}
```

***

* Nuclear_GasCore_LH2

Plume for liquid hydrogen powered nuclear engines with a closed cycle gas core reactor

```
PLUME
{
    name = Nuclear_GasCore_LH2
    transformName = thrustTransform
    localRotation = 0,0,0
    localPosition = 0,0,-2.8

    energy = 1
    speed = 1
    emissionMult = 1

    corePosition = 0,0,0
    coreScale = 2.2

    plumePosition = 0,0,0
    plumeScale = 0.8
}
```

***

* Nuclear_GasCore_Open_LH2

Plume for liquid hydrogen powered nuclear engines with an OPEN cycle gas core reactor x_x

```
PLUME
{
    name = Nuclear_GasCore_Open_LH2
    transformName = fxTransformPlume
    localRotation = 0,0,0
    localPosition = 0,0,-2.8

    energy = 1
    speed = 1
    emissionMult = 1

    corePosition = 0,0,0
    coreScale = 1

    plumePosition = 0,0,0
    plumeScale = 1
}
```

## Legacy Plumes
  
* Alcolox-Lower-A6  
![Imgur](http://i.imgur.com/Bq2LFQx.png)![Imgur](http://i.imgur.com/8kh6L2K.png)  
```
    PLUME
    {
        name = Alcolox-Lower-A6
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,5.5
        fixedScale = 0.9
        energy = 1
        speed = 1
    }
```
* Ammonialox  
![Imgur](http://i.imgur.com/xvHRnfd.png)![Imgur](http://i.imgur.com/vxvxH4M.png)  
```
    PLUME
    {
        name = Ammonialox
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,1.1
        fixedScale = 0.7
        energy = 1
        speed = 1
    }
```

* Cryogenic-UpperLower-125 

<img src="https://i.imgur.com/0tsO0Hr.png" width="257" height="450"/><img src="https://i.imgur.com/5ygnKyf.png" width="257" height="450"/>  

```
    PLUME
    {
        name = Cryogenic-UpperLower-125
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,0
        fixedScale = 1
        energy = 1
        speed = 1
    }
```
* Cryogenic-UpperLower-25 

<img src="https://i.imgur.com/NyY7VHH.png" width="257" height="450"/><img src="https://i.imgur.com/tzs7pNv.png" width="257" height="450"/>  

```
    PLUME
    {
        name = Cryogenic-UpperLower-25
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,0
        fixedScale = 1
        energy = 1
        speed = 1
    }
```
* Cryogenic-UpperLower-375

<img src="https://i.imgur.com/TEuQ5NJ.png" width="257" height="450"/><img src="https://i.imgur.com/ymzePWm.png" width="257" height="450"/>  

```
    PLUME
    {
        name = Cryogenic-UpperLower-375
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,0
        fixedScale = 1
        energy = 1
        speed = 1
    }
```
* Hydrogen-NTR  
![Imgur](http://i.imgur.com/djxzslQ.png)![Imgur](http://i.imgur.com/h2CecQ3.png)  
```
    PLUME
    {
        name = Hydrogen-NTR
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,0.7
        fixedScale = 1
        energy = 1
        speed = 1
    }
```

* Hydrolox-Lower  
![Imgur](http://i.imgur.com/l0Dn0yY.png)![Imgur](http://i.imgur.com/cEx9ew0.png)  
```
    PLUME
    {
        name = Hydrolox-Lower
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,5
        fixedScale = 1.4
        energy = 1
        speed = 1
    }
```
* Hydrolox-Upper  
![Imgur](http://i.imgur.com/6YVDp3P.png)![Imgur](http://i.imgur.com/1KVTRzv.png)  
```
    PLUME
    {
        name = Hydrolox-Upper
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,5
        fixedScale = 1.4
        energy = 1
        speed = 1
    }
```
* Hydynelox-A7  
![Imgur](http://i.imgur.com/m4lq8f4.png)![Imgur](http://i.imgur.com/GIkBFfA.png)  
```
    PLUME
    {
        name = Hydynelox-A7
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,0
        fixedScale = 0.7
        energy = 1
        speed = 1
    }
```

* Hypergolic-Apollo-SM  
_Add screenshots from FASA_
```
add config from FASA
```
* Hypergolic-Lower  
![Imgur](http://i.imgur.com/GN2FTQ7.png)![Imgur](http://i.imgur.com/nylgOAP.png)  
```
    PLUME
    {
        name = Hypergolic-Lower
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition =0,0,5
        fixedScale = 1.5
        energy = 1
        speed = 1
    }
```
* Hypergolic-Upper  
![Imgur](http://i.imgur.com/dnLTLmc.png)![Imgur](http://i.imgur.com/MLu9uOM.png)  
```
    PLUME
    {
        name = Hypergolic-Upper
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition =0,0,5
        fixedScale = 1.5
        energy = 1
        speed = 1
    }
```
* Hypergolic-OMS-Red  
![Imgur](http://i.imgur.com/gRdN3fE.png)![Imgur](http://i.imgur.com/XHrI6iE.png)  
```
    PLUME
    {
        name = Hypergolic-OMS-Red
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,0.5
        fixedScale = 1
        energy = 1
        speed = 1
    }
```
* Hypergolic-OMS-White  
![Imgur](http://i.imgur.com/F63z3fi.png)![Imgur](http://i.imgur.com/9BV4v8l.png)  
```
    PLUME
    {
        name = Hypergolic-OMS-White
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,-0.5
        fixedScale = 3
        energy = 1
        speed = 1
    }
```
* Hypergolic-Vernier  
![Imgur](http://i.imgur.com/o1fNPfk.png)![Imgur](http://i.imgur.com/X0KwIly.png)  
```
    PLUME
    {
        name = Hypergolic-Vernier
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,1
        fixedScale = 1
        energy = 1
        speed = 1
    }
```
* Ion-Argon-Gridded  
![Imgur](http://i.imgur.com/PHbnzUM.png)  
```
    PLUME
    {
        name = Ion-Argon-Gridded
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,0
        fixedScale = 1
        energy = 1
        speed = 1
    }
```
* Ion-Krypton-Gridded  
![Imgur](http://i.imgur.com/St2bnOk.png)  
```
    PLUME
    {
        name = Ion-Krypton-Gridded
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,-0.9
        fixedScale = 1
        energy = 1
        speed = 1
    }
```
* Ion-Krypton-Hall  
![Imgur](http://i.imgur.com/IhAhj98.png)  
```
    PLUME
    {
        name = Ion-Krypton-Hall
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,-0.05
        fixedScale = 1
        energy = 1
        speed = 1
    }
```
* Ion-Xenon-Gridded  
![Imgur](http://i.imgur.com/6MIfzhF.png)  
```
    PLUME
    {
        name = Ion-Xenon-Gridded
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,1
        fixedScale = 1
        energy = 1
        speed = 1
    }
```
* Ion-Xenon-Hall  
![Imgur](http://i.imgur.com/1OY6RC2.png)  
```
    PLUME
    {
        name = Ion-Xenon-Hall
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,0
        fixedScale = 1
        energy = 1
        speed = 1
    }
```

* Kerolox-Lower  
![Imgur](http://i.imgur.com/a9PQFyA.png)![Imgur](http://i.imgur.com/emyQguG.png)  
```
    PLUME
    {
        name = Kerolox-Lower
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,4
        fixedScale = 1
        energy = 1
        speed = 1
    }
```
* Kerolox-Lower-F1  
![Imgur](http://i.imgur.com/Fg5isR0.png)![Imgur](http://i.imgur.com/W9jL7O4.png)  
```
    PLUME
    {
        name = Kerolox-Lower-F1
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,0
        fixedScale = 1
        energy = 1
        speed = 1
    }
```
* Kerolox-Upper  
![Imgur](http://i.imgur.com/Otua9Ws.png)![Imgur](http://i.imgur.com/mWgDbIG.png)  
```
    PLUME
    {
        name = Kerolox-Upper
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,4
        fixedScale = 1
        energy = 1
        speed = 1
    }
```

* Kerolox-Vernier  

![Imgur](http://i.imgur.com/lcNaGuS.png)![Imgur](http://i.imgur.com/m7AfLbm.png)  
```
    PLUME
    {
        name = Kerolox-Vernier
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,0
        fixedScale = 1
        energy = 1
        speed = 1
    }
```

* Kerolox_LowerBlaze

![](https://i.imgur.com/iRpFQiL.png)![](https://i.imgur.com/JWNiF1N.png)

```
		PLUME
		{
		name = Kerolox_LowerBlaze
		transformName = thrustTransform
		localRotation = 90,0,0
		localPosition = 0,0,0
		emissionMult = 1
		speed = 1
		energy = 1

		blazePosition = 0,0,0
		blazeScale = 1.1

		plumePosition = 0,0,0
		plumeScale = 1.1

		streamPosition =0,0,0
		streamScale = 0.8

		flarePosition = 0,1.2,0
		flareScale = 0.1
		}
```

* Kerolox_LowerIbis

![](https://i.imgur.com/sV2HQpo.png)![](https://i.imgur.com/KKVPzXs.png)

```
    PLUME
    {
    name = Kerolox_LowerIbis
    transformName = thrustTransform
    localRotation = 0,0,0
    localPosition = 0,0,0
    emissionMult = 1
    speed = 1
    energy = 1

    lampPosition = 0,0,0
    lampScale = 0.5

    plumePosition = 0,0,0
    plumeScale = 0.4

    flarePosition = 0,0,0.3
    flareScale = 0.04

    }
```

* Kerolox_UpperEagle

![](https://i.imgur.com/o1ZLAjX.png)![](https://i.imgur.com/iQMKES0.png)
```
		PLUME
		{
		name = Kerolox_UpperEagle
		transformName = thrustTransform
		localRotation = 90,0,0
		localPosition = 0,0,0
		emissionMult = 1.5
                energy = 1
                speed = 1

		blazePosition = 0,0,0
		blazeScale = 0.2

		plumePosition = 0,-0.05,0
		plumeScale = 0.2

		flarePosition = 0,0,0
		flareScale = 0.02
		}
```

* Solid-Lower 
![Imgur](http://i.imgur.com/DdZ1ISv.png)![Imgur](http://i.imgur.com/EWLUwZY.png)  
```
    PLUME
    {
        name = Solid-Lower
        transformName = thrustTransform
        localRotation = 0,0,0
        flarePosition = 0,0,4
        plumePosition = 0,0,3
        fixedScale = 1
        energy = 1
        speed = 1
    }
```
* Solid-Upper  
![Imgur](http://i.imgur.com/xQrGHCZ.png)![Imgur](http://i.imgur.com/WvmjX8W.png)  
```
@PART[liquidEngine1-2]:BEFORE[RealPlume]:NEEDS[SmokeScreen]
{
    PLUME
    {
        name = Solid-Upper
        transformName = thrustTransform
        localRotation = 0,0,0
        flarePosition = 0,0,3
        plumePosition = 0,0,2
        fixedScale = 1
        energy = 1
        speed = 1
    }
```
* Solid-Sepmotor  
![Imgur](http://i.imgur.com/ERNfsx6.png)![Imgur](http://i.imgur.com/nZePega.png)  
```
    PLUME
    {
        name = Solid-Sepmotor
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,0.3
        fixedScale = 1
        energy = 1
        speed = 1
    }
```
* Solid-Vacuum  
![Imgur](http://i.imgur.com/4vNmFWP.png)![Imgur](http://i.imgur.com/zlqyVDp.png)  
```
    PLUME
    {
        name = Solid-Vacuum
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,0
        fixedScale = 1
        energy = 1
        speed = 1
    }
```
* Turbofan  
![Imgur](http://i.imgur.com/nxyHqhU.png)![Imgur](http://i.imgur.com/6M26KBs.png)  
```
    PLUME
    {
        name = Turbofan
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,-0.2
        fixedScale = 1
        energy = 1
        speed = 1
    }
    @MODULE[ModuleEngines*]
    {
        @name = ModuleEnginesFX
        %powerEffectName = Turbofan
        %spoolEffectName = Turbofan-Spool
    }
```
* Turbojet  
![Imgur](http://i.imgur.com/1DgZvY0.png)![Imgur](http://i.imgur.com/RpSJ3Tk.png)  
```
    PLUME
    {
        name = Turbojet
        transformName = thrustTransform
        localRotation = 0,0,0
        localPosition = 0,0,-0.2
        fixedScale = 1
        energy = 1
        speed = 1
    }
    @MODULE[ModuleEngines*]
    {
        @name = ModuleEnginesFX
        %powerEffectName = Turbojet
        %spoolEffectName = Turbojet-Spool
    }
```
  