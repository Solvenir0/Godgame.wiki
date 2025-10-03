World & Resources Design - v1.0
Goal: This document defines the key interactive objects and resources in the game world for the MVP.

1. World Generation
The world will be a single, large, procedurally generated map.

For the MVP, it will feature two main biomes: Grassland and Forest.

The map will be populated with the resources defined below.

2. Resources & Interactable Objects
These are the physical objects that agents can see and interact with.

A. Forageable Bush
Purpose: The primary, readily available food source for the nomadic tribe.

Spawning: Found commonly in both Grassland and Forest biomes.

Mechanics:

Food Amount: Each bush holds 100 units of food.

Harvesting: When an agent performs the Forage for Food action, they gather 10 units of food per second.

Depletion: Once all food is gathered, the bush becomes visually bare.

Regrowth: A depleted bush will regrow its food after 2-3 in-game days.

B. Wild Wheat
Purpose: This is not a primary food source initially. It's the key to the MVP's "Win Condition." Its true potential must be unlocked.

Spawning: Found in rare patches within the Grassland biome.

Mechanics:

Initial State: Cannot be foraged for food directly. Appears as simple tall grass.

Discovery Trigger: This is the object the player must target with their Whisper of Insight power.

Post-Discovery: Once "Basic Agriculture" is discovered, Wild Wheat becomes the seed source for building the first Farm Plot.

C. Water Source (e.g., River/Pond)
Purpose: Primarily an environmental feature for now. It makes the world feel more alive.

Spawning: Rivers will flow through the map, and ponds will appear in lower-lying areas.

Mechanics (Future): While we don't have a "Thirst" need in the MVP, agents will be programmed to prefer setting up camps near water, establishing a logical behavior pattern.
