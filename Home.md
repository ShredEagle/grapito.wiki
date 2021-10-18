# Grapito Wiki

## Systems and Techniques

### Interpolation

#### References

* [Smoothstep](https://en.wikipedia.org/wiki/Smoothstep)

### Camera 

#### References

* [ITSP Camera Explained](https://youtu.be/aAKwZt3aXQM)<br/>
  Overview of dynamic cameras in ITSP 2D game, with POI, input influence, transitions.
* [Super Mario World Camera Logic Review](https://youtu.be/TCIMPYM0AQg)<br/>
  Short presentation of different camera modes in SMW.

### High level states

It is about managing the top-level flow of the application (going splashscreen > main menu > game loading > game > pause ...).
This is sometimes referred as states or scenes.
The selected solution is to have the top-level loop call into a state-machine `update()`, which will forward to the current state (which might just be the game loop).

#### Discussions

* [Managing Game States in C++](http://gamedevgeek.com/tutorials/managing-game-states-in-c/) making me click about chaining-down `update()`.
* [Game State System](https://gamedev.stackexchange.com/questions/2423/alternative-to-game-state-system) argument to implement state stack.
* [Game State Stack](https://gamedev.stackexchange.com/questions/1783/game-state-stack) with an argument to prefer set over stack.


## Inspirations

### Visuals & Animation

* [Atropos](https://atroposjs.com/) parallax effects.