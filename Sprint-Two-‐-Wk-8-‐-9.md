## Sprint Two Pipeline

1. Finalise Climate Manager.
2. Set up Biome rules and types.
3. Procedural placement setup for all assets.

## Week 8

I adjusted the ClimateManager Precipitation code and updated PreciptiationTypes by using a Blueprint Enum. This will allow me to set Rain and Snow particle effects if I finalise the step 2 and 3 of the Sprint 2 pipeline.

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/f193f483-572f-485f-bdf6-a33f303bc822" />

Figure 5. Update Climate Function in BP_ClimateManager.

I then looked at setting up Abiotic data from the landscape and implementing this into the ClimateManager. I had to Line Trace the Height (Elevation Z) of the landscape first to get the height and slope.

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/c70e65b7-06f0-4640-8330-3f6497bab46e" />

Figure 6. GetLandscapeHeight Function.

Once I did this, I started to look at the GetClimateAtWorldLocation Function. This should specify Forest biomes naturally on moderate slopes with higher moisture, Grasslands should appear on flatter, drier areas with Cliffs emerging on steeper slopes. Fog should pool in valleys with high moisture. Currently I am still trying to work this code out at the moment. Below shows where I am up to with this function.

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/ecdd422a-6851-427a-8055-d3b4907569db" />

Figure 7. Screenshot of GetClimateAtWorldLocation function.


## Week 9

I adjusted GetLandscapeHeight by renaming the function, SampleElevationAndNormal and tidied up the code to reflect this. Afterwards, I created a new function to calculate the Slope angle - ComputeSlopeFactor. This uses a three trace-line calculation using X offset, Y offset and a Center line. I added prevention methods using an If, else if statement for when all traces don't return a hit.

<img width="800" height="500" alt="image" src="https://github.com/user-attachments/assets/42953a23-3725-4cf4-90b8-9c5fbb8b1a13" />

Figure 8. Screenshot of ComputeSlopeFactor function.

I created a new blueprint structure class called, ClimateSample. This structure will be used for biome sampling. It has similar functions to Climate Data, however the information is not reused.

<img width="550" height="500" alt="image" src="https://github.com/user-attachments/assets/de45f592-a514-4dfa-83c1-06c7b552f256" />

Figure 9. Screenshot of ClimateSample structure.

## Complications and challenges

Because a lot of the climate functions are maths nodes, I keep having to google each step. I am running out of time and have found trying to watch YouTube tutorial after YouTube tutorial takes too long as they often show a simpler solution than how I want to do it.

Abiotic date was supposed to look at mask information from the landscape, however I decided to instead look at sampling temperature, humidity, fog density, slope factor, elevation, and water proximity to determine biome placement for a more useable friendly system, allowing the Procedural Biome Generator to be utilised on more than one landscape without having to add in new data masks.

## What worked or did not work

While I have completed the checks for elevation and slope, I don't have enough code to determine if it will work yet or not. The code compiles correctly, but until I use the code to generate the biomes and add materials and assets, I cannot determine how much code I will need to adjust to determine whether it computes or not.

I am starting to get an understanding of what I am trying to make and finding solutions to blueprint code is slowly getting easier.

## Tasks Achieved

1. Completed SampleElevationAndNormal Function to get height and elevation factor for abiotic data.
2. Completed ComputeSlopeFactor for climate system using abiotic data.


## Tasks To Be Completed

1. WaterProximity function that returns a humidity base float - to help blend biomes close to water splines or lake actors.
2. Temperature function that is based on an elevation baseline and small noise for blending purposes.
3. FogDensity function which looks at humidity, elevation and TimeOfDay.
4. Complete GetClimateAtWorldPosition function for biome creation - uses SampleElevationAndNormal, ComputeSlopeFactor, WaterProximity, Temperature and FogDensity functions and outputs ClimateSample.
5. Biome Layer - rules and types of biomes
6. Procedural Placement Layer - static meshes and spline actors and foliage instances.
7. Particle Effects for rain and snow. Look at fog and cloud system.

## Future Project Overview

The climate system is scheduled to be completed in the third sprint during Week 10 and Break. Once this is completed, generating code rules for the different types of biomes needs to be done (Freshwater(rivers/streams/lakes), Roads/Paths, Cliffs, Forests/Grasslands, and Fog). Sprint Four (Weeks 11 and 12) will look at adding static meshes, spines and foliage instances and materials and setting up PCG for each biome. If there is time, particle effects for rain and snow will be created. Adjustments to code and experimentation with other landscapes will be conducted until submission date on 26th October.

Asset references will be added to [References](https://github.com/Tangl35/SGD240_Task3_PCGBiome/wiki/References#references) as the project will be using free assets created by third parties.

## Final To Do Tasks

### Sprint Three (Week 10 / Break)

- Completion of Climate system.
- Biome Layer rules and types.

### Sprint Four (Week 11 / 12)

- Procedural Placement Layer.
- Particle effects for rain, snow and fog.

### Final Sprint (Week 13 - Submission date 26th October)

- Experimentation and adjustments/debugging.