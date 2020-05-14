The existing model provides a good basis or the bones of a more complex groundwater modeling system. 

As the model production draws to a close for Geology 572, it is good to think about what the next steps are. The calibration that was done for the purposes of this class was not as robust as it would have been had we had more class time. The next step to calibration would have been sensitivity testing. This is the process by which you test the model to see which of the inputs is most important to the system. This is done through provision of more calibration targets and quantification of uncertainty. This next step is important as it helps narrow down/verify why or why not, your calibration values may be arbitrary or highly important to the system. Another possible step, may also be to make this model transiet or moving through time. After these steps, moving forward, we would look at contaminant transport. 

In our potential research questions, we began to think about what was the effect of the farming on this region and how was effecting the groundwater system. In this case, agriculture directly interfaces with the groundwater in a number of ways. The most direct way is through the seasonal irrigation pumpage to water crops. Our model captures this idea and while not insignificant, in the future, the next big questions relate to drainage and fertilizer/pesticide use. The agricultural dominance in this area is made possible by advances in fertilizer (specifically nitrates) and pesticide, that we know from USDA records, farmers in the area are absolutely applying to their croplands. However, no studies to date have looked at why the groundwater of the Sankoty/Tampico aquifers have not had significant contamination by nitrates, even though the Illinois River does have significant nitrate contamination. 

![](https://github.com/iordach1/GEOL572-GRL/blob/master/images/transportdiagram.png)

However, there are two important studies to highlight: Kelly,(1996) and Kelly & Ray, (1999). Kelly, (1996) and Kelly & Ray, (1999) are two case study based scientific paper/reports, which detail the results of tracking and trying to understand what was happening to nitrate, applied to irrigated cropland surfaces, in the subsurface and it's interactions with groundwater. The results found that the nitrate being applied to the fields, was being moved quickly (vertically) through the subsurface, due to relatively rapid recharge in Mason County as a result of precipitation and intensive irrigation. The nitrate that did not result in runoff to bodies of water/fluvial water, was found to undergo denitrification (a redox reaction occurring to eliminate nitrogen) at a depth that was shallow enough that drinking-wells were not pulling out significant concentrations of nitrate. Additionally, beyond not being pumped by drinking-wells, it also is not being significantly recycled through the irrigation well. Irrigation pumping does effect the rate of transport of the nitrate and it's movement through the aquifer however. 

Given this, it is important to start thinking about how nitrate transport is and would be modeled within our system. To do this, we would use the 'MT3D-USGS: Groundwater Solute Transport Simulator for MODFLOW' that supports the simulation of contaminant transport through a semi-complex system. One of the main benefits to this program, is that it would allow us to model both of the hypotheses for what is happening to nitrate in our system: 
- Hypothesis 1: Most of the nitrate being applied to the surface of the field is being transported via direct runoff into the streams/rivers in the GRL.
- Hypothesis 2: The nitrate that escapes direct runoff, is entering the groundwater system via recharge, but at relatively shallow depths undergoing denitrification and not impacting drinking-water wells. This case also requires that there are not significant/any drinking-water wells pulling from above the denitrification limit. 

It is possible to explore both hypotheses, due to MT3D's ability to not only model direct runoff contamination of water/fluvial bodies, but also model subsurface chemical reactions. In full, MT3D has 11 supported packages and I have listed all of these packages (explanations on the packages that are relevant to GRL: 
1) Advection - models the dominant process for contaminant transport in the subsurface. It refers to the transport of the contaminant caused by the bulk movement of flowing groundwater.
2) Basic Transport - basic transport of contaminants through groundwater transport, basically the package that initializes transport.
3) Dispersion - this package allows for dispersion of the contaminant and controls the vectors of dispersion within the groundwater flow in 3D.
4) Generalized Conjugate Gradient
5) Lake
6) PHT3D-PHREEQC Interface
7) Streamflow - comprehensive transport by fluvial water and its interaction with groundwater and groundwater recharge areas such as lakes or diversions and overland runoff.
8) Reaction - has the potential to model the denitrification of the nitrate with depth in our model. (Not 100% sure that reactive transport will not be necessary, but this would be a great place to start. 
9) Sink and Source Mixing - model component that would be potentially capable of allow us to set the surface as a layer of highly concentrated contaminant and model the mixing through recharge/interaction between the surface and groundwater.
10)Transport Observation
11) Unsaturated Zone



Finally, based on all the information presented herein, it seems unlikely at this point, that nitrate contamination of the groundwater supply is/should be a  major concern for the citizens/communities of the GRL's. 