# EventMakAR

AR storytelling authoring tool built as a standalone React component for the Super Friday workshop at the University of Michigan-Flint.

Lets student participants author AR stories by sequencing actions across five robot characters (Spider, Barbarian, Woman, Skeleton) and physical devices (Car, House, Garage, Helicopter, Catapult, Train, Truck, Airplane). Generates `Events.txt` in the exact JSON format expected by the Unity `buttonManager.cs` parser, with device specific action lists for each character.

Demonstrated live at the Super Friday workshop with student participants authoring AR stories using physical robots.

## Tech

- React (single component, `EventMakAR.jsx`)
- Outputs Unity compatible JSON event sequences
