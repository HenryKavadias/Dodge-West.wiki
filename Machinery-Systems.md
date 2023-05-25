## Damage System

Damage application in the game is managed by 3 key object components (scripts):
- Damager
- Damageable
- Health

For an object to take damage it need the Damageable and Health components. An object with the Damager component can interact (e.g. collide) with an object with a damageable component to damage it. When the Damageable component detects this interaction the damage is applied to the damageable objects Health component. When the health value of the object reaches zero it triggers a UnityEvent, a function in another script that makes alterations to the damaged object (e.g. substracts a life from the object, disables the object, respawns the object). Typically the object that is being damage is the player, but the damage components are systematically independent in a way where any object with the Damageable and Health component can be damaged.

In a game about throwing objects at the other player to damage and down them, thrown object damage is handled by the Velocity Damager component (script). This component is applied to any physics object that can be thrown or fall onto another damageable object (typically the player). It has a velocity threshold that limits the damage sensitivity of the object, an object that isn't moving fast enough won't do damage. This system is best described by the following diagram:
 
![Damage process diagram](https://github.com/HenryKavadias/Dodge-West/blob/master/GitHub-Wiki-Images/DamageProcess.png)

## Pickupable Object Structure
N/A