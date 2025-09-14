## Sprint Two Pipeline

1. Finalise Climate Manager.
2. Set up Biome rules and types.
3. Procedural placement setup for all assets.

## Week 8

I adjusted the ClimateManager Precipitation code and updated PreciptiationTypes by using a Blueprint Enum. This will allow me to set Rain and Snow particle effects if I finalise the step 2 and 3 of the Sprint 2 pipeline.

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/f193f483-572f-485f-bdf6-a33f303bc822" />

Figure 5. Update Climate Function in BP_ClimateManager.

I then looked at setting up Abiotic data from the landscape and implementing this into the ClimateManager. I had to Line Trace the Height (z location) of the landscape first to get the height and slope angle.

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/c70e65b7-06f0-4640-8330-3f6497bab46e" />

Figure 6. GetLandscapeHeight Function.

Once I did this, I started to look at the GetClimateAtWorldLocation Function. This should specify Forest biomes naturally on moderate slopes with higher moisture, Grasslands should appear on flatter, drier areas with Cliffs emerging on steeper slopes. Fog should pool in valleys with high moisture. Currently I am still trying to work this code out at the moment. Below shows where I am up to with this function.

<img width="700" height="500" alt="image" src="https://github.com/user-attachments/assets/ecdd422a-6851-427a-8055-d3b4907569db" />

Figure 7. GetClimateAtWorldLocation function.


## Week 9


## Complications and Challenges

Because a lot of the climate functions are maths nodes, I keep having to google each step. I am running out of time and have found trying to watch YouTube tutorial after YouTube tutorial takes too long as they often show a simpler solution than how I want to do it.

## What worked well


## What did not work well


## Tasks Achieved


## Tasks to be completed


## Future Project overview


## Final To Do Tasks

