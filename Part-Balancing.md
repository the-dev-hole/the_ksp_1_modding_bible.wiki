# Balancing for general stock-alike mods

# Balancing for stock-alike historical or real world part mods

### Balancing for Stock or 2.5x scale?

When it comes to balancing historical part mods you may have heard of balancing against stock parts or balancing for a solar system that's 2.5x the scale of the stock system. In fact both of these phrases refer to the same thing! Following these guidelines for your parts based on real world rockets will make them fit in the stock game without seeming out of place. Engines of similar size will _broadly_ perform similar to their stock counterparts.

However if you then try to build the actual rockets these parts are based on, you will likely find them overpowered. This is because **_the stock gameplay experience is an inherently overpowered balance._** This is so that the game is easier and more accessible. What you will find then is that if you place these parts into a system that's roughly 2.5x to 2.7x the stock system, the rockets will broadly fly a similar profile to their real world counterparts. For example a Titan II balanced with these rules can send a Gemini almost to the moon at stock scale but can only just barely send Gemini to low Kerbin orbit at 2.5x just like the real thing.

## Balancing engine performance

### Liquid Rocket Engines
* For Isp, use the real values where available or estimate what might be likely.
* For thrust, generally 1/4 of the real world value is used for sea level engines, and 1/2 the IRL thrust for vacuum optimised engines. Some mods such as Bluedog Design Bureau use 1/4 of IRL for vacuum engines as well. This is mainly since some engines have both sea level and vacuum versions, and some engines which fulfill the sustainer role splits the difference between being sea level optimised and vacuum optimised. Using 1/4 thrust for all types simplifies matters. The downside is such engines might seem a little under-powered compared to stock parts but the performance will feel more realistic :)
* Mass balancing is tricky with no real consistent rules. Some modders use a mass figure that will give 2/3 of the real engines' thrust to weight ratio. Bluedog Design Bureau uses a range of 15-36 TWR with a mass figure being chosen at discretion which will give an appropriate feeling TWR for the engine considering its role. For example on the upper end for high thrust booster engines. For really small engines or engines which are part of landers, you may have to increase the thrust beyond these rules, sometimes even higher than the real world value! Don't forget, playability is more important than absolute realism.

### Solid rocket boosters

For solid rocket motors, it is suggested to use the formula in the linked google spreadsheet. Made a duplicate of the sheet so you get your own editable copy. The formula was created by Bluedog Design Bureau contributor JSO.

https://docs.google.com/spreadsheets/d/1erPqp2mmBiJxMe7bn6QXr5Ig4-RFgQtT2nIiW0XrOuc/edit#gid=421973606

#### How to use
* Select the SRB tab in the linked spread sheet.
* Enter real world values for propellant mass, sea level and vacuum Isp, and vacuum thrust in the green cells.
* Use the resulting values for in game thrust, fuel units, cost etc from the resulting blue cells in your config.