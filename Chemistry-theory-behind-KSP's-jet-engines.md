###  Liquid Fuel to Intake Air chemistry

This design originally assumed KSP's liquid fuel was liquid hydrogen, as this seemed like the only fuel that would work simultaneously in a jet engine, chemical rocket, and nuclear rocket.  Hydrogen has the highest known [high heat value and low heat value](https://en.wikipedia.org/wiki/Heat_of_combustion) of modern propellants. This is also the simplest to understand: Hydrogen reacts with oxygen to produce heat and water vapour as an exhaust product.

I made the assumption that 'intake air' is similar to Earth's air, which is 78% nitrogen and 21% oxygen. A 100% efficient engine would burn all of the oxygen, exhausting nitrogen and water vapour. Other assumptions include 5 kilograms is one unit of fuel or oxidizer, or air.

`Clean burn needs 2 x H2 + 1 x O2 -> 2 x H2O'

`H2 atomic mass = 2, O2 atomic mass = 32`

`2 kmol H2 = 4 kg, 1 kmol O2 = 32 kg`

`4 kg H2 + 32 kg O2 -> 36 kg H2O + 479.2 MJ energy`

`4 kg H2 + 152.38 kg IA -> 36 kg H2O + 116.38 N2 + 479.2 MJ energy`

`20 kg H2 + 761.9 kg IA -> 180 kg H2O + 581.9 N2 + 2396 MJ energy`

`1 U H2 + 38.095 U IA -> 9 U H2O + 29.095 U N2 + 599.8 MJ energy (Assuming 1U = 5 kg) `

