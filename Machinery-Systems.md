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
- Child Object (Model): this parented object holds the visual model of the object, and the "Mesh Collider" which gives the object its physical form.

**Important**: objects that can be picked up by the player **must** be on the "Pickup" layer, otherwise they can't be.

Pickupable Objects are structured in this way to control the size of the object model and the pivot point of the object. Ideally the object models pivot point should be centered to as close to the middle of the object as possible (this can only be controlled by the model editing software), otherwise this can cause problems / bugs with the physics.

Example Screenshot (BeerBottle):
![Object Example](https://github.com/HenryKavadias/Dodge-West/blob/master/GitHub-Wiki-Images/ExampleObjectStructure.png)

## Altering an Objects' Material to be Transparent
When a player picks up an object it turns transparent to not block their vision, which is particularly important for larger objects.

Needs work:
(also works for object with complex model hierarchies). This is 
done by storing copies the objects’ material for all it meshes in a list, modifying the materials 
to be transparent, then resetting them when the object is thrown or dropped.
