Disclaimer: I am not a chemist, or jet propulsion engineer, or anything else outside of IT. This is what I learned after experimenting with the Advanced Jet Engines add-on in a Kerbin-like world with a thicker atmosphere.

### Shouldn't thicker air mean more thrust?

Yes, as it turns out, though it appears there are diminishing returns as atmosphere density increases.

Solely mimicking static thrust using NASA's [EngineSim](https://www.grc.nasa.gov/WWW/K-12/airplane/ngnsim.html) tool doesn't tell us much about KSP's stock jet engines as they're not 'real.' Fortunately, the developers of [Advanced Jet Engines](https://forum.kerbalspaceprogram.com/index.php?/topic/139868-13-advanced-jet-engine-v290-august-22-throttle-and-ramjet-improvements/) have gone to the trouble of simulating real-world jet engines in Kerbal Space Program, using NASA's EngineSim code in real time. This add-on even accounts for thicker ambient air.

Advanced Jet Engines replaces the stock engine characteristics with those from real-world versions. However, the stock internal part names are retained, so a player can install AJE, load their favourite jet aircraft, and start flying.

I installed Galileo's Planet Pack and changed the home world to his "super-Kerbin' planet Tellumo, and constructed several test craft to measure static thrust of each stock jet engine at different altitudes. I recorded my results in a spreadsheet available in my [Jet Engine Curve Extender](https://github.com/gordonfpanam/JetEngineCurveExtender) repository. I had made one mistake at first; basing the curves on engine behaviour with one atmosphere of density back at Kerbin. But then I redid the curves based on what one atmosphere of density would do at Tellumo. After that, the AJE behaviour was a closer match to that of the stock engines.

It appears smaller turbofan engines get the most benefit from thicker air; the Juno and Wheesley analogues performed quite well up to two atmospheres, and the Wheesley even more so up to five atmospheres. The Goliath seemed to benefit only up to about 1.5 atmospheres, after which performance would 'flatten' out. The remaining engines behaved similarly, with linear performance improvements up to about two atmospheres before levelling off and continuing linear up to twelve atmospheres.

### Pressure vs Density

Just to clarify: There is a difference between density and pressure, which is something I didn't know before this experiment. The stock engines' atmCurve float curves are based on atmospheric density, not pressure.  The surrounding pressure and air speed will have other affects on a jet engine in real life, but in Kerbal Space Program the stock jets are not impacted by air pressure; they have a single atmosphereCurve line. And as it turns out, AJE didn't indicate any significant differences in specific impulse based solely on pressure, according to the numbers I recorded.

So I've referred to "one atmosphere" here as in atmospheric density, as this is what impacts jet engine thrust. Rockets are impacted more on the surrounding air pressure than the air density.

### Moar Thrust means Moar Fuel, er, Oxidizer :(

While specific impulse doesn't change, the amount of air does mean more combustible material in the air, and if you're not careful with the throttle you'll burn a lot more fuel (on Tellumo) or oxidizer (on Eve).

The Zephyrus engine, having the greatest performance boost, also risks overheating more as a consequence of burning more Explodium and Oxidizer. The Atlas similarly suffers from overheating.

I could have adjusted the heat tolerances of these engines, but in Eve's denser air you also gain more lift at first.  I'd watch that throttle carefully, until you get to about 20 km up, where the density is a closer match for Kerbin.