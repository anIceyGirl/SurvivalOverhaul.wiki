## Temperature Thresholds
 As defined in api > temperature > TemperatureEnum.java
```java
public enum TemperatureEnum
{
        //Value(low, high)
	FROSTBITE(0, 6), // You start dying.
	COLD(7, 12),
	NORMAL(13, 18),
	HOT(19,24), // The player will begin to sweat. This grows in intensity as the player gets hotter.
	HEAT_STROKE(25,30); // You start dying.
}
```  

## Temperature effects
- #### Frostbite
   Value 0 - 6  
   If you game is in peaceful you wont be damaged by frostbite.   
   If your game is normal and your health is under a **half heart** you wont be damaged anymore 
   and if its set to easy once you get to **five hearts** you wont be damaged anymore.
- #### Heat Stroke
   Value 25 - 30   
   If you game is in peaceful you wont be damaged by Heat Stroke.   
   If your game is normal and your health is under a **half heart** you wont be damaged 
   anymore and if its set to easy once you get to **five hearts** you wont be damaged anymore.

## Temperature altering effects
- #### Heat Resistance
   Makes you invulnerable to Heat Stroke.
- #### Cold Resistance
   Makes you invulnerable to Frostbite.

## Temperature Enchantments
- #### Thermal Barrier
   Effects
- #### Cooling Barrier
   Effects
- #### Adaptive Barrier
   Effects
