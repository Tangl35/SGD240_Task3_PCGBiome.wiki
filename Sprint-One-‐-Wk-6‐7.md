## Sprint One Pipeline

1. Create HeightMap for Base Terrain
    - Use simplex or fractal noise
    - OR real height map
2. Look into climate system
    - Research how to implement this
    - Is this necessary or too complex ??

## Week 6

I came down with the flu during the end of week 5 and beginning of week 6. This postponed the start date of the project until the end of week 6. I still had not looked into creating a HeightMap using simplex or fractal noise and when I started researching this, it seemed to be more complicated than needed. There is a way to create a simplex noise material in Unreal Engine, but you need to convert this to a texture before you can use it in the Landscape Tool. I couldn't seem to find out how to do this and started looking at other ways of generating a HeightMap without manually creating one as this would take longer and I was already behind in my schedule.

There are many ways to creating HeightMaps;
1. Specialised terrain software
2. Sculpting Tools in Unreal
3. Real-World Data
4. Image Editing Software - GIMP, Photoshop
5. 3D Software - Blender, Maya, etc


Specialised terrain software like Terragen and World Machine seemed to be more complex than this project needed it to be and I didn't want to waste time trying to learn another system just to create a HeightMap for my Procedural Biome Generator. The same went for image editing software and 3D software as there seemed to be too many ways to generate images and trying to pick the best one seemed to take longer than it should. I still hadn't recovered from being sick, and didn't want to waste more time on this than necessary. Real-World data seemed to be the most practical. 

Open Topography seemed to be the best place to generate HeightMaps after some research. Once I found a few HeightMaps and downloaded them, I discovered I then needed a different program to convert the files to .png so they could be used in Unreal. I found a crude but effective way of uploading the .tiff file into Canva.com and then creating the .png files needed. After checking the Unreal Engine Landscape Technical Guide and deciding on a 2017 x 2017 size landscape, I uploaded the png file into my project.

I decided to use the most current version of Unreal Engine 5.6 as I still liked the idea of using the Nanite system for better detail and created a Third Person game project. This would enable me to compare the scale of a playable character to the landscape and biome system as I went.

I created a new level and used the Env. Light Mixer to add light and atmosphere to my world. This may be adjusted later for lighting purposes only. When I imported the .png file into the landscape tool, I discovered it was way too sloped. I reduced the z scale to 40 instead of 100, but while this created a better leveled-out world, it may not be ideal for water and didn't show enough of a mountain range. The use of both artistic license and programming is needed for landscape design and I feel the landscape will need to be adjusted for water systems as I go.

<img width="2043" height="831" alt="Screenshot 2025-08-31 at 3 37 17 pm" src="https://github.com/user-attachments/assets/572eab73-4d9b-4b87-a611-d46bfc47b28b" />
Figure 1. Screenshot of importing of .png HeightMap file into Unreal.

I decided to use the landscape tools to reduce the intensity of the mountains as this wouldn't help when creating the different biomes.

<img width="1566" height="831" alt="Screenshot 2025-08-31 at 3 38 01 pm" src="https://github.com/user-attachments/assets/70b6ddde-df81-488c-bcfd-92f39a42a5f4" />
Figure 2. Screenshot of imported landscape.

<img width="1566" height="831" alt="Screenshot 2025-08-31 at 4 18 54 pm" src="https://github.com/user-attachments/assets/79d966e4-059f-425c-8794-987e7f60c024" />
Figure 3. Screenshot of landscape adjusted using landscape sculpting tools.

## Week 7

Once I had a manageable landscape terrain, I started working on generating a climate simulation for wind, temperature, moisture and precipitation. I created a Blueprint User Defined Structure called, ClimateData to hold climate variables: Wind, Temperature, Moisture and Precipitation. These float values have a min and max range with a default value. Wind will determine the speed of the wind controller on the landscape. Temperature will affect moisture and precipitation, determining the dryness of each biome. Moisture will determine whether there is enough water molecules in the air for fog based on temperature. Precipitation will be determined by how much moisture is in the air and what temperature it is to generate rain or snow comparatively.

I made a new Blueprint actor, BP_ClimateManager to control and update climate values. I created a CurrentClimate variable and made it into the ClimateData structure type. Using Event Tick, I Set ClimateData and split the structure pin so each climate variable was separated.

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

I originally wanted to use a simplex or fractal noise algorithm to generate a base HeightMap for the terrain, however finding a way to create this within Unreal Engine became tedious as there didn't seem to be much information on how to do this OR I was not using the correct phrasing when searching on how this could be done. Google AI assist mentioned it could be done using a noise material, then creating a texture based on this, but did not point me in a direction on how this was achieved. I decided to look at 'real world' HeightMaps as an alternative as this step is only to set up a base terrain for the biome generator.

Finding Real World HeightMaps proved to be more complicated due to working with a Mac as most systems required Windows to use.

### Climate Manager

I could not find much information concerning how to set this the climate simulation properly. There is a lot of vague explanations online and a few tutorials, but not enough to show how to set it up properly. ChatGPT was a little more helpful in suggesting how this could be done, however I still had to determine how to mathematically create a blueprint function to update the climate information. I am still unsure if this will work or not.

### GitHub

After committing to GitHub the first time, an error keeps popping up when trying to 'Fetch origin'. It is not sending all necessary information and I'm not sure if this will affect pulling the repository for the lecturers for assessment. I have emailed Arden in regards to this and he questioned whether the folder is in an auto-syncing location. It is, but this has never affected repositories in the past as long as the folders are completely downloaded onto the computer itself. I may have to look into this later if the lecturer cannot download it properly for final assessment.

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

Completion of Sprint One tasks with optional expansion being low priority. A Biome Generator will need to be established for main terrain biomes (Cliffs (mountain range), forest, grassland). This will apply rules for each biome based on climate data. Lastly, implementation will be last which includes all output data - terrain materials and mesh spawning, foliage assets, dynamic weather systems (rain, snow and fog particle systems, and wind direction). This will involve procedural generation and include asset hierarchy, clustering probabilities and volume sampling, as well as splines and pathfinding elements for freshwater, roads/paths and fences. Collision and density concerns will be high priority for all assets.

Sprint Two:

1. Finalise Climate Manager.
2. Set up Biome rules and types.
3. Procedural placement setup for all assets.