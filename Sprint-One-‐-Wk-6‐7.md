## Sprint One Pipeline
\
1. Create HeightMap for Base Terrain
    - Use simplex or fractal noise
    - OR real height map
2. Look into climate system
    - Research how to implement this
    - Is this necessary or too complex ??
\
## Week 6
\
I came down with the flu during the end of week 5 and beginning of week 6. This postponed the start date of the project until the end of week 6. I still had not looked into creating a HeightMap using simplex or fractal noise and when I started researching this, it seemed to be more complicated than needed. There is a way to create a simplex noise material in Unreal Engine, but you need to convert this to a texture before you can use it in the Landscape Tool. I couldn't seem to find out how to do this and started looking at other ways of generating a HeightMap without manually creating one as this would take longer and I was already behind in my schedule.

There are many ways to creating HeightMaps;
1. Specialised terrain software
2. Sculpting Tools in Unreal
3. Real-World Data
4. Image Editing Software - GIMP, Photoshop
5. 3D Software - Blender, Maya, etc


Specialised terrain software like Terragen and World Machine seemed to be more complex than this project needed it to be and I didn't want to waste time trying to learn another system just to create a HeightMap for my Procedural Biome Generator. The same went for image editing software and 3D software as there seemed to be too many ways to generate images and trying to pick the best one seemed to take longer than it should. I still hadn't recovered from being sick, and didn't want to waste more time on this than necessary. Real-World data seemed to be the most practical. 
\
Open Topography seemed to be the best place to generate HeightMaps after some research. Once I found a few HeightMaps and downloaded them, I discovered I then needed a different program to convert the files to .png so they could be used in Unreal. I found a crude but effective way of uploading the .tiff file into Canva.com and then creating the .png files needed. After checking the Unreal Engine Landscape Technical Guide and deciding on a 2017 x 2017 size landscape, I uploaded the png file into my project.

I decided to use the most current version of Unreal Engine 5.6 as I still liked the idea of using the Nanite system for better detail and created a Third Person game project. This would enable me to compare the scale of a playable character to the landscape and biome system as I went.

I created a new level and used the Env. Light Mixer to add light and atmosphere to my world. This may be adjusted later for lighting purposes only. When I imported the .png file into the landscape tool, I discovered it was a little too sloped. I reduced the z scale to 40 instead of 100, but while this created a better leveled-out world, it may not be ideal for water if this was needed. The use of both artistic license and programming is needed for landscape design and I feel the landscape will need to be adjusted for water systems as I go.

<img width="2043" height="831" alt="Screenshot 2025-08-31 at 3 37 17 pm" src="https://github.com/user-attachments/assets/572eab73-4d9b-4b87-a611-d46bfc47b28b" />
Figure 1. Screenshot of importing of .png HeightMap file into Unreal.

I decided to use the landscape tools to reduce the intensity of the mountains as this wouldn't help when creating the different biomes.

<img width="1566" height="831" alt="Screenshot 2025-08-31 at 3 38 01 pm" src="https://github.com/user-attachments/assets/70b6ddde-df81-488c-bcfd-92f39a42a5f4" />
Figure 2. Screenshot of imported landscape.

<img width="1566" height="831" alt="Screenshot 2025-08-31 at 4 18 54 pm" src="https://github.com/user-attachments/assets/79d966e4-059f-425c-8794-987e7f60c024" />
Figure 3. Screenshot of landscape adjusted using landscape sculpting tools.

## Week 7
\

## Complications and Challenges
\
### Illness
During Week 6 I was unable to begin Task 2 and 3 due to illness. This impacted the commencement date of the project and the first sprint.

### HeightMap generation
I originally wanted to use a simplex or fractal noise algorithm to generate a base HeightMap for the terrain, however finding a way to create this within Unreal Engine became tedious as there didn't seem to be much information on how to do this OR I was not using the correct phrasing when searching on how this could be done. Google AI assist mentioned it could be done using a noise material, then creating a texture based on this, but did not point me in a direction on how this was achieved. I decided to look at 'real world' HeightMaps as an alternative as this step is only to set up a base terrain for the biome generator.

Finding Real World HeightMaps proved to be more complicated due to working with a Mac as most systems required Windows to use.

## What worked well

## What did not work well

## Tasks Achieved

## Tasks to be completed

## Sprint Two overview