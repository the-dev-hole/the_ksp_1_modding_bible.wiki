This balancing guide pertains to the balancing of stockalike mods aimed at the recreation of present or past real-world spacecraft, including:
* Blue Dog Design Bureau (BDB)
* Tantares
* Commonwealth

Ensure you're familiar with [general stockalike balancing principles](https://github.com/the-dev-hole/the_ksp_1_modding_bible/wiki/General-Stockalike-Part-Balancing) first before continuing.

## Tools

* [The BDB Historical Part Balance Spreadsheet](https://docs.google.com/spreadsheets/d/1erPqp2mmBiJxMe7bn6QXr5Ig4-RFgQtT2nIiW0XrOuc/edit?usp=sharing) is used as the standard for calculating parts balance across recreative mods. The provided link is to a view-only version of the file, so make a copy to your own Google Drive first in order to edit and use the calculator yourself.


# Engine performance

## Liquid Rocket Engines

### Specific impulse (Isp)
* Use the real values where available, or estimate what might be likely.

### Thrust
* Generally, use 1/4 of the real-world value for sea level engines, and 1/2 for vacuum-optimised engines.
* Some mods like BDB use the 1/4 principle for vacuum engines as well. This is mostly due to how many engines have both sea level and vacuum versions, or fulfil a sustainer role instead. Using 1/4 thrust for all types simplifies matters. The downside is such engines might seem a little under-powered compared to their stock equivalents, but performance will nonetheless feel more lifelike. 
* For really small engines or engines which are part of landers, engine thrust may need to be buffed beyond 1/4, sometimes even higher than the real world value! Don't forget, playability is more important than absolute realism.

### Mass and TWR
* Mass balancing is tricky as there still exists no consistent ruleset. 
* Some modders use a mass figure that will give 2/3 of the real engines' thrust to weight ratio.
* BDB targets a range of 15-36 TWR, chosen to give an appropriate feeling TWR for the engine's role. A booster would be given a TWR on the higher end of that range, for example.

## Solid rocket motors

It is recommended that SRB balance be derived from the given Google Sheets calculator. The solid rocket motor calculator uses formulae created by Bluedog Design Bureau contributor JSO, and works for both lower and upper stage solid motors.

1. In the BDB Part Balance Spreadsheet, select the **SRB** tab at the bottom of the window.
2. Enter real-world values for propellant mass, sea level and vacuum Isp, and vacuum thrust in the green cells.
3. The blue cells will provide the resulting values for in-game thrust, fuel units, cost, and so forth.

# Fuel tanks

Two approaches are given for fuel tank balance:

* The **stockalike approach** involves simply configuring the fuel tank with a similar amount of fuel as a stock tank of the same size. As KSP parts are 62.5% the size of their real-life counterparts, if you follow the above engine guidelines your rocket should yield performance that approximates its real-life counterpart with this approach.

* If above method is still somehow not satisfactory, or you wish for more accuracy, the **20% approach** is match the propellant quantity in-game to that 20% of the real world propellant mass. The result from this approach may be a little out-of-line with stock tanks, but not hugely so.

Both are methods are detailed below.

## Stockalike approach

The Bluedog Design Bureau tank worksheet is used by several other historical part mods for this purpose. You may also follow the guidance [todo] in the general stockalike mod balancing page.

1. In the BDB Part Balance Spreadsheet, select the **LF/Oxidizer Tanks** tab at the bottom of the window.
2. Enter in the _in-game_ height and diameter of your tank into the green cells in columns `B` and `C`. If the tank is conical, enter the top diameter in column `E`.
3. Use values in blue cells for your config.
4. Column `Q` (orange cells) will provide an appropriate cost range. Based on this range, manually enter a cost you feel is appropriate into purple cell in column AA. If the value falls within the range in column `Q` and does not produce a negative (red) result in column `AC`, use this figure for your cost in the part config.


### 20% approach

* Similar to above, use the **LF/Oxidizer Tanks** tab.
* Replace the formula in column `L` with a value that will give 20% of the real total propellant mass in column `M`. Use the output from the blue cells as above.

### Fuel Types
* The abstracted stock propellant combination of ``Liquid Fuel`` and ``Oxidizer`` (LFO) can be used to represent rocket stages using Kerosene + Liquid Oxygen and most hypergolic bi-propellant combinations such as AZ50+NTO. While its not an exact match, the densities of these combinations are in a similar enough range that this simply works well.
* Cryogenic fuels however, have lower density. If you modeled a rocket stage based on a real cryogenic rocket and then filled the calculated volume with dense LFO, the stage would have far too much performance. Giving the cryogenic engines real world ISP with LFO would also be problematic. Nerfing the ISP to something lower still doesn't solve the problem entirely since the stage has too much propellant mass. These problems are present in the Saturn V derived parts in the Making History expansion for KSP!
* Therefore it is recommended to use cryogenic fuel resources as defined in Community Resource Pack for ``Liquid Methane + Oxygen`` and ``Liquid Hydrogen + Oxygen`` combinations. As with kerolox, the ``Liquid Oxygen`` portion will continue to be represented by default ``Oxidizer`` in game.
* The fuel to oxidizer ratio from Nertea's CryoTanks mod should be used. ``15:1`` for ``LH2+Oxidzer`` and ``3:1`` for ``Methane+Oxidizer``
* To configure your tank, use the **LF/Oxidizer Tanks** tab in the BDB spreadsheet. Calculate the volume of your tank as if it were an LFO tank. Note the total fuel units (LF+O) figure in column ``L``.
* Take the figure from column ``L`` and paste into the green ``size`` cell in the **Tank Type Worksheet** for the relevant tank type. Use the output from the blue cells in your config.
* Alternatively if using the 20% method, experiment with a value directly in the **Tank Type Worksheet** until you get close to the desired propellant mass in the purple cell.

### Special tank types and boil-off
[todo]

### Additional notes on tweaking performance
[todo]