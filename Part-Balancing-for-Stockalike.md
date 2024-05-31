This article covers general part balancing theory that should be applicable across all kinds of stock and stockalike mods.

# General balancing theory

Kerbal Space Program was never initially developed as a highly accurate simulation of spaceflight, agency administration, or even orbital dynamics in general. While this has provided a lot of leeway for modders to sculpt varying experiences, a dozen years of ad-hoc development and lack of focused design also translates to a very esoteric and, frankly, quite clumsy network of performance figures, mass numbers, cost, and technology tree factors that don't quite all mesh together.

Nonetheless, many guiding principles remain quite constant and are useful for the act of balancing parts mods. Outlined below are some common tenets that should be observed in stockalike parts modding.


## Stock scale and 2.5x scale use the same balance

In order to make KSP easier and more accessible, stock parts in the game are famously overpowered—while in the real world a lot of consideration must be taken to carefully design a rocket for different stages of flight, in-game it's trivial enough to slap a Mainsail on the bottom of a set of jumbo fuel tanks and build an SSTO without even trying. Examination by modders has determined that, while the stock system is 1/10 the size of the real-world Solar system, parts in-game are only nerfed to about 1/4 performance versus their real-world equivalents. In other words, engines in-game are about 2.5 times more powerful than they should be, likely due to reasons of ease and accessibility for new players. 

The simplest way to approximate the relative performance of real-world rockets is by scaling up the in-game solar system about 2.5x its original size*. For example, a Titan II recreated with their stock equivalents in the base game can deliver a Gemini-like payload almost to the Mun/Moon. In a scaled 2.5x game, though, that same rocket will only barely manage to deliver Gemini to low Kerbin/Earth orbit, much closer to its performance in reality.

As a result, parts balance for 1.0x and 2.5x scales is considered one and the same within the stockalike community. Playing at 1.0x is effectively considered a kind of easy mode, hence the 2.5x scale being a popular choice among experienced players of the game.

_* The actual number is closer to about 2.7x._

## Engine balancing

The two primary stats to pay attention to when balancing an engine is its thrust-to-weight ratio (TWR) and Isp.

At its most basic form, engine balancing should ensure that TWR and Isp are inversely proportional: engines should be powerful, or efficient, but not both (and hopefully not neither). Of course, deviation from this exists, but the TWR/Isp relationship should be the guiding principle for determining engine balance. An engine that is more powerful _and_ more efficient _can_ exist, but should come at some other cost, such as expense, lack of control (such as gimbal), or an absurd science requirement.

Courtesy of TripleChii, a TWR/Isp graph mapping all stock engines as well as those from a number of popular parts mods can be found [here](https://www.desmos.com/calculator/juanqoxboc).



# Genre-specific balancing theory

* **[Part Balancing: Stockalike Recreative](https://github.com/the-dev-hole/the_ksp_1_modding_bible/wiki/Part-Balancing:-Stockalike-Recreative)** covers mods that aim to facilitate recreations of real-world spacecraft, past or present. Includes Blue Dog Design Bureau, Tantares, etc.