## Controls / Abilities Descriptions
Note: all movement is controlled with physics, not direct transform/position manipulation.

- **Movement**: Controls the direction the player moves in
- **Aiming**: Controls the direction the player is facing
- **Jump**: Makes the player character jump up vertically
- **Dodge**: Makes the player character dash in the direction they are moving
- **Crouch**: Lowers the player's perspective, halves their physical height, and reduces their movement
- **Grab** and **Drop**: Pick up the object that you are looking, causing it to position in front of the player. Pressing the same button again will drop the object
- **Throw Object**: Throws the object the player is currently holding 
- **Load Item**: Store an item in the players limited inventory. The player can throw the object on top of their inventory stack if they haven't grabbed an object.

### Throw Force calculation:
This is done by applying an impulse force to it in the direction the player is facing. The amount of force applied is based on the total mass of the object. Force applied is controlled by a power function that alters the amount of throw Power Per Unit of mass (**ppu**) is applied to an object when thrown. Lighter objects have a higher ppu than heavier objects. This throw power function was calculated using the following guide data:

| Object Mass (x)  | ppu (y) |
| ------------- | ------------- |
| 1  | 100  |
| 5  | 50  |
| 10  | 35  |
| 20  | 25  |
| 100  | 20  |

Anything that is lighter than 1 mass is capped at 100ppu.

Power function that uses all the above data points: 

_y = 89.206x^-0.362_

Calculation for force applied on object: 

_**force applied** = ppu(y) * current object mass_

Modified version where all ppu values have been reduced by 20 (the last data point is set to 1):

_y = 107.38x^-0.98_

This subtracted 20 is substituted for a **flat throw power** which is also a modifiable variable: 

_**force applied** = (ppu(y) + **flat throw power**) * current object mass_

## Control Schemes
Note: Load Item ability hasn't yet been implemented.

### Keyboard and Mouse
![Keyboard and Mouse image](https://github.com/HenryKavadias/Dodge-West/blob/master/GitHub-Wiki-Images/WASD.png)

### Gamepad (Xbox Controller)
![Gamepad image](https://github.com/HenryKavadias/Dodge-West/blob/master/GitHub-Wiki-Images/Xbox.png)
