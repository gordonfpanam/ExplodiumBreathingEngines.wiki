Disclaimer: I am not a chemist, or jet propulsion engineer, or anything else beyond IT. This is what I remember from high school chemistry. Corrections will gladly be accepted.

The end result of this chemistry is that an explodium-breathing engine would use about 2.2 times the oxidizer as a normal KSP jet engine uses liquid fuel to get the same thrust. This lets us establish the specific impulse values for the engines, but it doesn't yet explain how much ambient air these engines would need.

### Hydrogen to oxygen

This design originally assumed KSP's liquid fuel was liquid hydrogen, as this seemed like the only fuel that would work simultaneously in a jet engine, chemical rocket, and nuclear rocket.  Hydrogen has the highest known [high heat value and low heat value](https://en.wikipedia.org/wiki/Heat_of_combustion) of modern propellants. This is also the simplest to understand: Hydrogen reacts with oxygen to produce heat and water vapour as an exhaust product.

I made the assumption that 'intake air' is similar to Earth's air, which is 78% nitrogen and 21% oxygen. A 100% efficient engine would burn all of the oxygen, exhausting nitrogen and water vapour. Other assumptions include 5 kilograms is one unit of fuel or oxidizer, or air.

Some technobabble terms: a 'mol' or [mole](https://en.wikipedia.org/wiki/Mole_(unit)), is 6.02 x 10^23 molecules. One mole of something with an atomic mass of one will have a mass of one gram. A '[Joule](https://en.wikipedia.org/wiki/Joule)' is a unit of work or energy, and may be used for heat, potential energy, kinetic energy, and so on. 'High heat value' and 'low heat value' is the amount of energy produced from a chemical reaction and is expressed in megajoules per kilogram of fuel. The value for 'low' heat accounts for energy lost to vapourization of water produced in the reaction.

First, the chemistry behind a hydrogen - oxygen reaction, extrapolated to include KSP's intake air:

`Clean burn needs 2 x H2 + 1 x O2 -> 2 x H2O`

`H2 atomic mass = 2, O2 atomic mass = 32`

`2 kmol H2 = 4 kg, 1 kmol O2 = 32 kg`

`4 kg H2 + 32 kg O2 -> 36 kg H2O + 479.2 MJ energy`

`4 kg H2 + 152.38 kg IA -> 36 kg H2O + 116.38 N2 + 479.2 MJ energy`

`20 kg H2 + 761.9 kg IA -> 180 kg H2O + 581.9 N2 + 2396 MJ energy`

`1 U H2 + 38.095 U IA -> 9 U H2O + 29.095 U N2 + 599.8 MJ energy (Assuming 1U = 5 kg) `

I make a direct correlation between heat value and thrust, which might not be correct, but it'll do for comparing against whatever hydrocarbon might be in an atmosphere.

This establishes a baseline of one unit LqdFuel to 38 units IntakeAir to produce a certain amount of energy, or a certain amount of thrust. Most jet engines in KSP use lower ratios than 38:1 representing wasted fuel or less-than-optimal exhaust products, but some use higher, such as the Panther in dry mode (40:1), Wheesley (127:1), and Goliath (227:1).

### Ethane to oxygen

All hydrocarbons will react with oxygen to produce carbon dioxide and water. How much carbon dioxide and how much water depends on how long the hydrocarbon chain is. There is a variance between different chains, but they all produce very similar energy values for high heat and low heat.

600 megajoules per unit is a very high energy value to hit. No hydrocarbon can match it, especially the hypothetical ethane (C2H6) that may exist in Eve's atmosphere. In this example I made the assumption that "ExpVapour" is only 10% ethane similar to how IntakeAir would only be 21% oxygen. The rest is carbon dioxide that the engine would 'pull' through, like how real jet engines draw and exhaust nitrogen in the ambient air.

`Clean burn needs 2 x C2H6 + 5 x O2 -> 4 x CO2 + 6 x H2O`

`C2H6 atomic mass = 30, O2 atomic mass = 32`

`2 kmol C2H6 = 60 kg, 5 kmol O2 = 160 kg`

`60 kg C2H6 + 160 kg O2 -> 176 kg CO2 + 108 kg H2O + 3114 MJ energy`

`600 kg ExV + 160 kg O2 -> 176 kg CO2 + 108 kg H2O + 540 kg CO2 + 3114 MJ energy`

`120 U ExV + 32 U O2 -> 35.2 U CO2 + 21.6 U H2O + 108 kg CO2 + 3114 MJ energy (Assuming 1U = 5 kg)`

`3.75 U ExV + 1 U O2 -> 1.1 U CO2 + 0.675 U H2O + 3.375 U CO2 + 97.31 MJ energy (Assuming 1U = 5 kg) `

This ratio is 3.75 units ExpVapour to 1 U Oxidizer, but only produces 1/6th of the energy. We'd have to use six times the oxidizer and draw six times the amount of vapour from the air to match a hydrogen - oxidizer thrust, which prompted me to reduce the specific impulse values of the explodium-breathing engines to 1/6 of the original values to use six times the oxidizer. Alternately I could reduce the thrust and increase the specific impulse.

### RP-1 to oxygen

Instead I asked about to see if hydrogen really was our in-game Liquid Fuel. Most postings and KSP lore suggest the fuel is a variant of [RP-1](https://en.wikipedia.org/wiki/RP-1), a mixture of hydrocarbons including kerosene.  I'm not sure how one would use RP-1 in a nuclear engine, but this made sense for the chemical rockets and jet engines KSP uses.

RP-1 is an interesting beast, with an approximate atomic mass of 175 and a chemical formula that's a ratio of one carbon atom per 1.953 hydrogen atoms. For the purpose of calculating a heat value per mass, we can invent a fictional hydrocarbon of C1000H1953 and do our chemistry similar to the ethane chemistry above.

`CnH1.953n atomic mass = 175, O2 atomic mass = 32`

`1 x C1000H1953 + 1000 x O2 + 488.25 x O2 -> 1000 x CO2 + 488.25 H2O`

`1 kmol C1000H1953 + 1488.25 kmol O2 -> 1000 kmol CO2 + 488.25 kmol H2O`

`1750 kg C1000H1953 + 47616 kg O2 -> 44000 kg CO2 + 8788.5 kg H2O + 75270 MJ energy`

`350 U C1000H1953 + 9523.2 U O2 -> 8800 U CO2 + 1757.5 U H2O + 75270 MJ energy (Assuming 1U = 5 kg)`

`350 U C1000H1953 + 45348.6 U IntakeAir -> 8800 U CO2 + 1757.5 U H2O + 35825.4 U N2 + 75270 MJ energy (Assuming 1U = 5 kg)`

`1 U C1000H1953 + 130 U IntakeAir -> 25.14 U CO2 + 5.02 U H2O + 102.36U N2 + 215.0 MJ energy (Assuming 1U = 5 kg) `

This logic only works because we can think in terms of 6.02 x 10^23 molecules per mole; '488.25' oxygen molecules can't exist, but 488.25 moles of oxygen makes sense.

Compared to hydrogen, RP-1 used in KSP jet engines would exhaust nitrogen, carbon dioxide and water vapour; all hydrocarbon reactions with oxygen produce carbon dioxide and water, but depending on the engine's efficiency and any impurities in the air, you never get a perfect reaction and often get less efficient exhaust products such as carbon monoxide. In KSP this is represented by an engine's IntakeAir to LqdFuel ratio.

Once reduced down to KSP mass units, we get a baseline of 130 U IntakeAir to 1 U LqdFuel producing 215 megajoules of energy and a corresponding amount of thrust. Only the Goliath exceeds the 130:1 ratio. But this energy baseline means we only need 2.2 times the oxidizer and ExpVapour to get the same thrust, and specific impulse would be 45% of the original values instead of 16%.

This is where we get our specific impulse numbers, and thus our oxidizer usage rates, for these engines. The next step is determining how much ambient explodium vapour an engine needs to burn those 2.2 units of oxidizer.