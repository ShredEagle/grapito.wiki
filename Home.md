# Grapito Wiki

## Game design

### Game mode ideas

* Climb-race (with first player pushing the camera). Goal: pushing other candidates out of the lower border.
  * variant: The up vector rotates.
* The bottom is lava. Goal: Do not get touched by rising fluids.
* Duck hunt. Goal: (stationary ?) players must hit the ducks first.
* Deathmatch: Start with 3 lives, grapple hits decrement them. Goal: Survive.
* Coin race. Goal: Collect the most coins
* King of the hill.
* Parkouuur!
* Golf: Reach a point with the minimal total amount of rope / start with a limited amount of rope and go as far as possible (or finish a puzzle).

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

## Assets & Resources

### Graphics

#### Backgrounds 
* https://craftpix.net/product/destroyed-city-parallax-backgrounds/
* https://dinvstudio.itch.io/

#### Icons
* https://iconoir.com/

### Audio

#### Main Menu music
* https://www.dl-sounds.com/royalty-free/80s-countdown/
* https://www.dl-sounds.com/royalty-free/dash-runner-loop/

#### In-game music
* https://www.dl-sounds.com/royalty-free/8-bit-arcade4-return/
* https://www.dl-sounds.com/royalty-free/tipple-chipper/
* https://www.dl-sounds.com/royalty-free/blazer-rail-2/

#### SFX
* https://uppbeat.io/sfx/search/video%20game

### Localization

* https://github.com/PolyglotGamedev

## Milestones & Follow-up

![Grapito milestones](https://i.ibb.co/2MJ0fwY/Suivi-projet-grapito.png)

### RIDA

tbd