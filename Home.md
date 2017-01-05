Welcome to the RimWorldMod_ProgrammableVents wiki!

This page will focus on explaining how to properly use the programmable vents.


***
## Programmable vent logic

The programmable vents will behave like the vanilla vents in those configurations:
- Room 1 T° ≤ Target T° ≤ Room 2 T° 
- Room 1 T° ≥ Target T° ≥ Room 2 T°  

This means that once a room is at the target temperature, the programmable vent will let the air flow and help the other room reach the target temperature.

## How to use

### Basics

To better use the mod, you will have to choose 2 temperatures for the rooms you would like to heat:
- the ![#1589F0](http://placehold.it/15/1589F0/000000?text=+) minimum temperature, ex: 18°C
- the ![#f03c15](http://placehold.it/15/f03c15/000000?text=+) maximum temperature, ex: 24°C

The ![#1589F0](http://placehold.it/15/1589F0/000000?text=+) minimum temperature should be set to link the HEATED rooms to the living rooms.  
The ![#f03c15](http://placehold.it/15/f03c15/000000?text=+) maximum temperature should be set to link the COOLED rooms to the living rooms.  
The other rooms should use the ![#1589F0](http://placehold.it/15/1589F0/000000?text=+) minimum temperature.

### Warning

- Please take into account that you should not use only programmable vents as doing so will prioritize regulating the close rooms to the heaters/coolers. If a room is far from the heated/cooled rooms, it may never get regulated as the ones in-between may loose/gain temperature too fast to reach target temperature.  
  - To solve this, you should build several heated rooms (or cooled rooms if the environment is hot) or build a really efficient one in the middle of your buildings.  

- Don't forget that the vents are meant to equalize temperature. If the weather is really hot, make sure your freezers are kept cold enough, especially if you are storing something inside.

### Advice

- If your environment is really hot or really cold, you should use the ambient temperature to cool/heat your rooms with programmable vents using the same logic than explained in the "Basics". Doing so, the temperature should be kept at good levels and you will save energy.

- With programmable vents, you will be able to make better use of devices generating heat. If the environment is cold, you should build rooms around them and use programmable vents to regulate.  
  - You should be able to create a cooler AND a heater room using only Coolers by following this logic, saving energy on Heaters. Try setting the Coolers target to -100°C if using this method to replace a heater.