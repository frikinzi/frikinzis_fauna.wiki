The **breeding mechanics** have been overhauled as of the 1.4.0 update for birds in Minecraft version 1.16.5+. In 1.5.0, fish breeding was added. 

## Bird Breeding

To breed two birds, one must find a male and a female. Some birds have sexual dimorphism - that is, one can distinguish sexes based on appearance (in many instances, the male is more colorful), but others cannot be distinguished so easily. To determine the sex of a bird, use the Frikinzi's Guide item on a bird. The guide will also tell you what food they prefer (although there are more options than shown on the guide).

<img src="https://imgur.com/IZ9imYk.png" width = 400>

_Examples of sexual dimorphism in birds_

After a male and female are found, feed them with the appropriate food and they should mate, laying a random number of eggs with a maximum **clutch size** that varies between species (can be configured for each species). Each egg will hatch in 5-10 minutes, and a hatching animation will display when there are less than 500 ticks (25 seconds) left. To view the status of an egg, use Frikinzi's Guide on it.

<img src="https://imgur.com/BWd6x0T.png" width = 400>

_A clutch of eggs laid by a pygmy geese pair_

The player can pick up an egg with an empty hand (by right clicking, not hitting). However, be aware that this resets the hatch time (logging off and logging back in also resets hatch time). Beware that any damage will kill an egg.

An egg may or may not hatch, which is determined by an individual species's **hatch chance** (again, can be configured). If the egg breaks and nothing hatched, you must breed the parents again for another chance. If a baby bird hatched, congratulations! Just keep the baby bird safe from skuas, which attack all baby animals.

## Fish Breeding
<img src="https://i.postimg.cc/65jcxhKx/2023-03-08-18-36-50.png" width = 400>

_Arapaima roe_

Fish can be bred using their preferred food item. You can either feed fish by throwing the item into the water or directly feeding a fish with your hand. Once a fish eats the food, if there is another fish within a certain radius of it, it will lay some roe. These roe will hatch around 6000 ticks (5 minutes) by default, but this setting can be changed in the config. 

As of 1.7.0, fish can only be bred with the crafted items algae wafer and fish food. Algae wafers are for herbivores, and fish food are for carnivores/omnivores.

Note: there is a bug where fish roe in 1.18 die in water due to not being registered as a water entity. To work around this, I suggest making the hatch time very short (i.e. 100 ticks) so that they hatch before they drown.
