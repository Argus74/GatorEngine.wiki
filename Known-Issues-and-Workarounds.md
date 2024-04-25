## Trigger Boxes
### Issue  
Trigger boxes are currently only functional for entities with a tag that matches the "Trigger Tag."
### Workaround  
Ensure that the tag of the entity is correctly set to "Trigger Tag" for trigger actions to execute.

## Jump Actions
### Issue  
Actions designated as "Jump" or "GiveJump" require the entity to have a RigidBody component to function. Without it, the action will not execute.
### Workaround  
Verify that all entities intended to perform jump actions have a RigidBody component attached.

## Entity Component Dependencies
### Issue  
If an entity is targeted by an action that it does not support due to missing components (e.g., a "GiveJump" action targeting an entity without a CRigidBody), the action will fail silently.
Workaround  
Ensure that entities have all the necessary components for the actions they are meant to receive.

## UI Connection for Collectables
### Issue  
The "UI to Connect" property for Collectables requires the name (not the tag) of the entity, which must have a CText component with the Collectable boolean enabled to show the counter.
Workaround  
Use the name of the entity, not the tag, and ensure the CText component's Collectable boolean is set to true.

## Selection Boxes
### Issue  
The boundaries for selection boxes around entities are inconsistent, depending on available components.
### Workaround  
The selection box will prioritize the entity's Sprite or Animation components for its bounds; if neither is present, it will default to 50 times the entity's Transform scale.

## Scene and Window Scaling
### Issue  
Scene content does not dynamically scale with the window size adjustments. Similarly, background prefab sprites are fixed in size and won't adjust to the window size changes.
### Workaround  
Design scene content with fixed window sizes in mind.

## Asset Serialization
### Issue  
Uploaded assets are not serialized with the scene, leading to undefined behavior when sharing .scene files across different instances of GatorEngine.
### Workaround  
When sharing scenes, ensure all assets are included and properly set up in each instance of the engine.

## Lua Script Functions
### Issue  
Lua scripts require both Start() and Update() functions to be defined. Scripts missing either function will not execute.
### Workaround  
Confirm that both Start() and Update() functions are present and properly defined in your Lua scripts.