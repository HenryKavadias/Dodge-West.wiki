## Damage System
Damage application in the game is managed by 3 key object components (scripts):
- Damager
- Damageable
- Health

For an object to take damage it needs the Damageable and Health components. An object with the Damager component can interact (e.g. collide) with an object with a damageable component to damage it. When the Damageable component detects this interaction the damage is applied to the damageable objects Health component. When the health value of the object reaches zero it triggers a UnityEvent, a function in another script that makes alterations to the damaged object (e.g. subtracts a life from the object, disables the object, respawns the object). Typically the object that is being damaged is the player, but the damage components are systematically independent in a way where any object with the Damageable and Health component can be damaged.

In a game about throwing objects at the other player to damage and down them, thrown object damage is handled by the Velocity Damager component (script). This component is applied to any physics object that can be thrown or fall onto another damageable object (typically the player). It has a velocity threshold that limits the damage sensitivity of the object, an object that isn't moving fast enough won't do damage. This system is best described by the following diagram:
 
![Damage process diagram](https://github.com/HenryKavadias/Dodge-West/blob/master/GitHub-Wiki-Images/DamageProcess.png)

## Pickupable Object Structure
All objects that can be picked up by the player in the game have the following components:
- Rigidbody: gives the object physics
- Velocity Damager (script): damages objects with the damageable component if it is moving fast enough to overcome the threshold
- Trigger capsule Collider: this collider doesn't give the object its physical shape, it creates an area around the object that the player pickup script uses to pick up the object without directly looking at the model (mostly used for smaller objects)
- Outline Script: creates an outline around the object model, which is switched on when the player is looking at the object. This uses the free asset Quick Outline from the Unity Asset Store: https://assetstore.unity.com/packages/tools/particles-effects/quick-outline-115488
- Child Object(s) (Model): this parented object holds the visual model of the object, and the "Mesh Collider" which gives the object its physical form.

Objects that are damageable will also have the following components/scripts:
- Self Velcity Damager: damages the object when it collides with any other object hard enough.
- Damageable: allows the object to be damaged
- Health: tracks the objects health and triggers events/functions when it reaches zero (Spawner, then Destoryer)
- Spawner / Spawn and copy velocity: Spawns an effect or object in place of the object. If an object has a broken/fragmented variant, the Spawn and copy velocity script will be used. what it does is spawns the broken variant and copies the velocity and angular velocity of the original object onto all the fragments of the broken variant to give a more realistic break of the object. If the object doesn't have a broken variant, the regular spawner script will be used, usually to spawn a partical effect showing the player that the object has broken apart, or in the case of an explosive object, a blast wave effect.
- Destroyer: destroys/deletes the object from the scene. Used last after the object runs out of health and has played its "OnDie" effects.

**Important**: objects and their child objects that can be picked up by the player **must** be on the "Pickup" layer, otherwise they can't be.

Pickupable Objects are structured in this way to control the size of the object model and the pivot point of the object. Ideally the object models pivot point should be centered to as close to the middle of the object as possible (this can only be controlled by the model editing software), otherwise this can cause problems / bugs with the physics.

Example Screenshot (BeerBottle):
![Object Example](https://github.com/HenryKavadias/Dodge-West/blob/master/GitHub-Wiki-Images/ExampleObjectStructure.png)

Broken objects are structure under a single parent object that holds or the fragements. Each fragment is a pickupable object:
![Object Example](https://github.com/HenryKavadias/Dodge-West/blob/master/GitHub-Wiki-Images/BrokenObjectStructure.png)

## Altering an Objects' Material to be Transparent
When a player picks up an object it turns transparent (see through) to not block their vision, which is particularly important for larger objects. The system required for this mechanic are as follows:

![Basic object transparent change image](https://github.com/HenryKavadias/Dodge-West/blob/master/GitHub-Wiki-Images/Object-made-transparent-system.png)

Before any changes/alterations are made to the objects material, a copy of this material is stored or referenced from a resource folder that holds all of the default materials (the latter solution is safer for memory regarding the same object being picked up multiple times). Once this copy is stored, the material can be altered to be transparent. This is done by modifying the objects' material/texture to be transparent. This is done with two alterations to the material component in order:

1. Change the render mode to Transparent
2. Lower the alpha colour value (from 255 to 200, this can be lower)

While accessing and changing the materials alpha colour is straight forward, changing the render mode isn't. Unity version 2022.2.4f1 has no easy way of switching the render mode for a material. There are 4 different rendering modes for Unity materials: Opaque, Cutout, Fade, and Transparent. Changing to any of these rendering modes for a material at runtime requires 7 different alterations to it (and that is assuming you are using the standard shader mode for the material). To manage these alterations, a public static C# class/object is used to enact these 7 changes, not just for the Transparent render mode, but all of them:

![Standard shader material render mode manager image](https://github.com/HenryKavadias/Dodge-West/blob/master/GitHub-Wiki-Images/Standard-shader-material-render-mode-manager.png)

This class can be called from any script to change the render mode of a material. In this case, it's used in the pickup object script to change the render mode of the material attached to the model of the object that is picked up. When the object is dropped or thrown, its material is replaced with the stored copy/reference made before it was altered, reverting it back to its previous state (Note: this doesn't fully work with materials that are altered at runtime, but not picked up. However, that is currently out of scope and isn't a pressing issue with the current version of the project).

There is however one problem with the current solution, it doesn't account for object structure. The typical structure of a pickup-able object is a parent object that holds the rigidbody and damage (script) components, and a child object that holds the model and collider components (See "beer bottle" example in previous section). The Material is always going to be attached to the child object, so it is what has to be accessed for material modification. But what if a object has multiple child object models, each with a different material. This means that we need to get a list of all the materials per model, by getting the number of children an object has, and getting its material if it has a model, then applying the change to each material after it's copied/referenced. Finally, the last consideration is the entire structure of a pickup-able object, the parents' child objects might be parented not directly to the parent, but each other. This would be done to form a structural context for the entire mode (table top has its four legs parented to it), or randomly for testing purposes:

![Complex object structure image](https://github.com/HenryKavadias/Dodge-West/blob/master/GitHub-Wiki-Images/ComplexObjectStructure.png)

To address this, two recursion functions with foreach loops are used:
- First to store the original material and apply the transparency change
- Second to revert the material change when the object is thrown/dropped

This is the general system to apply and revert the material change on pickup able objects, no matter how complex their model structure is:

![Transparency material recursion system image](https://github.com/HenryKavadias/Dodge-West/blob/master/GitHub-Wiki-Images/TransparencyMaterialRecursionSystem.png)

This system works for any object structure using a standard shader and with objects with only 1 material, evident with the test object:

Picked up object:

![Picked up object image](https://github.com/HenryKavadias/Dodge-West/blob/master/GitHub-Wiki-Images/BeforeComplexObjectDropped.png)

Dropped object:

![Dropped object image](https://github.com/HenryKavadias/Dodge-West/blob/master/GitHub-Wiki-Images/AfterComplexObjectDropped.png)

## Load System
The player is able to "load" objects into their inventory, which they can then throw if they aren't already holding an object infront of them. There are 3 different restrictions place on the players ability to load items:
- Item limit: can only carry a set number of items
- Carry Capacity: the mass of all the items in the list is track which can't exceed the player carry limit
- Unloadable Objects: Objects that aren't marked (with a boolean variable) as "loadable" can't be loaded, but can still be picked up

When an object is loaded, a reference of it is added to the players inventory list. It is then disabled, meaning nothing else can interact with the object. 

When the object is thrown from the players inventory, it is reposition and enabled at the players pickup point, then the throw force is applied to it. The object is also removed from the player inventory reference list.

When a player dies, they drop all the objects in their inventory. Effectively repositioning and enabling them on the players body.

Objects that are loadable are highlighted in Green:

![LoadableHighlight Image](https://github.com/HenryKavadias/Dodge-West/blob/master/GitHub-Wiki-Images/LoadableHighlight.png)

Objects that aren't loadable are highlighted in Red:

![UnloadableHighlight Image](https://github.com/HenryKavadias/Dodge-West/blob/master/GitHub-Wiki-Images/UnloadableHighlight.png)

The typical interactive process the player follows when loading objects into their inventory follows as such:

![Load System Process diagram](https://github.com/HenryKavadias/Dodge-West/blob/master/GitHub-Wiki-Images/LoadSystemUseabilityDiagram.png)