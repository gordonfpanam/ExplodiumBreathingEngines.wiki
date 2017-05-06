Disclaimer: I am not a chemist, or jet propulsion engineer, or anything else outside of IT. This is what I remember from high school chemistry, and corrections will be gladly accepted.

I used values present in the original jet engine configuration values to come up with these numbers. The end result of this tuning determined the amount of ExpVapour each engine would need to sustain combustion with an aircraft's oxidizer store. There are two approaches to this, but only one approach lets us take the abundance of this vapour, as defined in the ExplodiumVapour.cfg file here, and give it direct impact on engine performance.

### Special case of Eve's atmosphere

The chemistry originally assumed that ExpVapour was 10% of the ambient air, as suggested in the KSP Wiki entry for Eve. Since the introduction of planetary resource configurations, this has changed, but let's start with the basic assumption of 10% usable hydrocarbon per unit of 'IntakeExp' or whatever.

With the 27:1 oxygen to RP-1 usage, or 130:1 IntakeAir to LqdFuel usage, a little fuel goes a long way with the surrounding ambient air. When making an engine with the fuel in the ambient air, you'll need a lot of oxidizer; we determined 0.375 U ethane to 1 U oxygen would produce about 45% of the energy, or using the original 10% suggestion, 3.75 U ExpVapour to 1 U Oxidizer.

Using this baseline of 3.75:1, I looked at the ratios for the existing engines and compared them against the 130:1 ratio determined for RP-1. Take the Goliath, for instance; its 227:1 ratio is 1.75 times more efficient than the baseline.

To make the Atlas match the Goliath's efficiency, I took the 3.75:1 ratio and multiplied it by 1.75 to get 6.54:1. All of the other modified engines use their original ratios as a guide against the 130:1 baseline.

Now to get that ExpVapour to the engines, the intakes had to be changed into resource harvesters, as there is no general purpose intake module in KSP for resources other than IntakeAir. It's possible to fake IntakeAir and then turn checkForOxygen = false, but then you end up with jet engines that work on Duna. Or Jool. Or above the sun.

Instead I used ModuleResourceHarvester per JadeOfMaar's suggestions, and using the 10% baseline made harvesters that would draw in about the same ExpVapour as a corresponding intake would draw in IntakeAir. I only had the stationary intake rates to go by, but after some tuning I could change the efficiency values for each harvester to closely match their IntakeAir counterparts. I had to reload KSP many times to get the harvesters to match the intakes.

The end result there was the Atlas harvester would have an efficiency value of 18.0, which would match the stationary IntakeAir rate of the Goliath intake. Harvester rates would increase when the harvester was in motion. machCurve doesn't seem to have an effect on harvesters like it does on intakes though.

But because you only need a little bit of hydrocarbon to react with a lot of oxygen to get energy and thrust, you didn't need much ExpVapour gathered to drive the engines. The engines were, as a result, limited by altitude and speed (atmCurve and velCurve).

### General case of hydrocarbon vapour in any atmosphere

Because we're dealing with Kopernicus planet packs where worlds could have varying amounts of hydrocarbon vapour in the air, I had to re-evaluate the harvester efficiency and engine ratios to account for the minAbundance and maxAbundance values for those worlds.

Rather than using the Eve-specific case of 3.75 U ExpVapour to 1 U Oxidizer, I reverted to the original baseline of 0.375 U ethane to 1 U oxygen. I then re-tuned the harvester efficiencies such that a harvester would only harvest maxAbundance percent of the ExpVapour that the original intake would gather IntakeAir. For instance, on Eve's 10% I adjusted each harvester's stationary rate to match 10% of the stationary IntakeAir rate.  The Atlas harvester was reduced to an efficiency of 1.8 instead of 18.0.

This presents a new problem however. If we're only using 0.375:1 ExpVapour to Oxidizer, this means we only need trace amounts of ExpVapour in the air to satisfy these engines. Our Atlas engine under this assumption has a much lower ratio of 0.655:1. Play testing with this ratio suggests even Titan's 1.4% methane could drive an oxidizer engine, just because we only need a little fuel to go with a lot of oxidizer. Going faster in the air just harvests more of the stuff.

### The reality is...

...even with only trace amounts of ambient hydrocarbon needed to fuel an oxidizer engine, we'd still need to deal with the environment these engines would operate in. On Eve, such an engine would have to draw and exhaust over five times the inert gas with that energy to get the thrust. Fortunately, there's a lot of usable ambient hydrocarbons to do it with. On Titan the story would be one of extreme cold, where the low heat value would have to overcome ambient temperatures close to -180 Celsius, and water vapour exhaust would quickly coat the engine in ice.

The intake / harvester components will need further tuning to match the realities of trying to extract a hydrocarbon from the surrounding air, and maybe even leak it out as the air gets thinner. The engines are still more speed and altitude constrained than resource constrained, but this was the case with the stock jet engines as well, to prevent 'intake spam' abuse.

These engines may still be cheat engines to a degree, but only if the resource is in the air.
