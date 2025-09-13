## Sprint One Pipeline

1. Create HeightMap for Base Terrain
    - Use simplex or fractal noise
    - OR real height map
2. Look into climate system
    - Research how to implement this
    - Is this necessary or too complex ??

## Week 6

I had the flu during week 5 and 6. This postponed the start date of the project until the end of week 6. Due to delays, I decided to use real world data as a HeightMap.

I used Open Topography to generate a few HeightMaps. After checking the Unreal Engine Landscape Technical Guide and deciding on a 2017 x 2017 size landscape, I uploaded the png file into my project. The z axis of the landscape warped the terrain and this needed to be reduced to level out the terrain better. I still needed to adjust the terrain manually to create a landscape that would be useful for the biome system.

<img width="700" height="500" alt="Screenshot 2025-08-31 at 3 37 17 pm" src="https://github.com/user-attachments/assets/572eab73-4d9b-4b87-a611-d46bfc47b28b" />

Figure 1. Screenshot of importing of .png HeightMap file into Unreal.

I decided to use the landscape tools to reduce the intensity of the mountains as this wouldn't help when creating the different biomes.

<img width="700" height="500" alt="Screenshot 2025-08-31 at 3 38 01 pm" src="https://github.com/user-attachments/assets/70b6ddde-df81-488c-bcfd-92f39a42a5f4" />

Figure 2. Screenshot of imported landscape.


<img width="700" height="500" alt="Screenshot 2025-08-31 at 4 18 54 pm" src="https://github.com/user-attachments/assets/79d966e4-059f-425c-8794-987e7f60c024" />

Figure 3. Screenshot of landscape adjusted using landscape sculpting tools.

## Week 7

I started working on generating a climate simulation for wind, temperature, moisture and precipitation. I created a Blueprint User Defined Structure called, ClimateData to hold my climate variables. I then made a new Blueprint actor, BP_ClimateManager to control and update climate values. A CurrentClimate variable was created using the ClimateData structure. On Event Tick, I Set ClimateData and split the structure pin so each climate variable was separated.

### Temperature

From Temperature pin - Get game time in seconds node plugged into SIN and multiply this by 0.1. Using a Clamp integer function to return values between -50 and 50 degrees, I added a Make Climate Data structure node to update temperature variable.

### Wind

To update the Wind variable, I added a Random Float in Range node, with values of -0.01 - 0.01 and Clamped integer values between 0 and 1 before pinning it to the Make Climate Data node.

### Moisture

A Lerp node was used to gradually blend current Moisture value with a Random Float in Range node between 0 and 1 with a factor of 0.001 so the moisture change was slow and gradual. This was then pinned into Moisture pin in Make Climate Data node.

### Precipitation

Precipitation was determined by the Moisture value pin in Set Current Data node. A condition of moisture more than 0.7 was used to add a Random Float in Range of 0 to 1 and update the Precipitation value in Make Climate Data node. If moisture was less than 0.7, then a value of 0.0 was returned to Precipitation.

I am unsure as to whether the precipitation update is connected properly and will have to experiment once I have visual particle effects to show this.

## Complications and Challenges

### Illness/Work

During Week 6 I was unable to begin Task 2 and 3 due to illness. This impacted the commencement date of the project and the first sprint. Work has also impacted production time due to management commitments.

### HeightMap generation

I originally wanted to use a simplex or fractal noise algorithm to generate a base HeightMap for the terrain, however finding a way to create this within Unreal Engine became tedious as there didn't seem to be much information on how to do this OR I was not using the correct search parameters. Google AI assist mentioned it could be done using a noise material, then converting this to a texture, but did not point me to how this was achieved.

### Climate Manager

I could not find much information concerning how to set this up. There are vague explanations and a few tutorials online, but not enough to show how to set it up properly. ChatGPT was a little more helpful in suggesting how this could be done, however I still had to determine how to mathematically create the blueprint function to update the climate information. I am still unsure if this will work or not.

### GitHub

After committing to GitHub the first time, an error keeps popping up when trying to 'Fetch origin'. It is not sending all necessary information and I'm not sure if this will affect pulling the repository for the lecturers for assessment. I emailed Arden regarding this and mentioned auto-syncing location. I may have to look into this later if the lecturer cannot download it properly for final assessment.

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/2790d71c-6972-4c44-9ba9-71af17d9a535" />

Figure 4. GitHub error

## What worked well

Currently, the project is not in a position of development to know if components are in working order or not.

## What did not work well

Using simplex or fractal noise height maps did not go as planned as I was hoping to use various HeightMap layers to manipulate natural erosion patterns to help determine possible locations of rivers or bodies of water biomes. In the end, using real life HeightMaps needed to be manipulated as well. This could be due to the quality of the HeightMap obtained.

## Tasks Achieved

1. HeightMap imported into Unreal Engine project and a basic terrain established.
2. ClimateData Blueprint Structure established with values for Temperature, Wind, Moisture and Precipitation.
3. Blueprint ClimateManager created and basic functions established to update climate data.

## Tasks to be completed

1. Completion of Climate Update function to include options for rain or snow determined by temperature and precipitation values.
2. Optional expansion - add curves or data tables to incorporate realism into biome system - temperature drops at night and wind gust cycles.

## Sprint Two overview

Completion of Sprint One tasks with optional expansion being low priority. A Biome Generator will need to be established for main terrain biomes (Cliffs (mountain range), forest, grassland). This will apply rules for each biome based on climate data. Lastly, implementation of output data - terrain materials and mesh spawning, foliage assets, dynamic weather systems (rain, snow and fog particle systems, and wind direction).

Sprint Two:

1. Finalise Climate Manager.
2. Set up Biome rules and types.
3. Procedural placement setup for all assets.