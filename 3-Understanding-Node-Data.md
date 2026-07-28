## Summary
The goal of this page is to explain the type of data being collected on your node and how that correlates to real objects in the sky

**Key Views Discussed:**
* Radar and 10s Max Hold
* ADSB
* Tracker Preview

You can access all of these views from [your node](http://owl.local/)

## The Basics
What is bistatic radar? Hopefully you have read some of the basics from [our website](https://retina.fm/), this image from our website shows a basic diagram of what is happening:

<img width="455" height="413" alt="image" src="https://github.com/user-attachments/assets/a41f6e98-022c-4bab-ad82-f717ff5b3ed6" />

Hopefully you have chosen an antenna and frequency such that your system is now able to detect signatures in the sky.  To detect an object in the sky your reference antenna detects the baseline pilot signal and then compares it to the surveillance antenna picking up any reflections of that original signal off of nearby objects which will have a slight difference in phase due to the [Doppler Effect](https://www.youtube.com/watch?v=Ur3F-JLdq_Q).  We can then calculate relative distance based on the phase difference being seen.

Phase shift example:

<img width="1107" height="500" alt="image" src="https://github.com/user-attachments/assets/2d49e4dd-9087-4387-ad95-414a2a6f0d6d" />

The output of those differences in phase shift are shown in the Passive Radar live data plot

## Radar and 10s Max Hold
The Passive Radar live data output plot is an instantaneous snapshot of the different phase shift reflections with a strong signal to noise ratio  compared to the baseline pilot signal.  Instead of showing the literal shift in phase which we could do, instead we show the shift in Hz compared to the baseline signal. Then we also calculate the time it takes for the signal to travel from the object to the surveillance to calculate range in kilometers. 

So if you are using a 200MHz signal the phase shift will be calculated up to 200MHz +/-300Hz, in other words an instantaneous point on a graph it could be at a phase shift of 200,000,084Hz and a range of 10km in the sky which is then plotted on the graph

<img width="1128" height="400" alt="image" src="https://github.com/user-attachments/assets/2196e2b0-3f3b-4723-ade3-ac369b77deb4" />

Then to step up the visualization we don't just want an instantaneous point in time, but a 10s interval of detections received to understand the flight path of an object.  This is what a 10s max hold plot gives you a picture of.

<img width="1369" height="500" alt="image" src="https://github.com/user-attachments/assets/ac2b1825-67cc-410c-91b5-a722900e4f58" />

Imagine [a car driving by you](https://www.youtube.com/watch?v=P8wx2ckyENk), as it's coming at you you hear its horn at a higher pitch due to the compression of the sound wave which would puts the plot of the car in the 0 to +300 upper half of the doppler map.  At some point it drives by you at the closest point of approach (CPA) which is when the track then crosses the 0Hz x axis.  Then as it's driving away you hear the sound switch to a lower frequency as the wave is elongated which puts it in the 0 to -300 lower half of the doppler map.

<img width="1283" height="400" alt="image" src="https://github.com/user-attachments/assets/b69af58c-1ab0-4f7b-86d5-d60bfdaea87b" />

One issue you run into with a bistatic passive radar system is that it does not tell you the location of the plane on a map, only the range and speed so when you see a detection, it could be at any any range on a circumference around your node location.

<img width="1305" height="400" alt="image" src="https://github.com/user-attachments/assets/77b8bf35-4ee0-4154-9d47-0663c9382554" />

In reality your antenna is probably directional and has a certain cone of detection so we don't have to worry about the whole radius around your location.  Unfortunately we currently don't account for which direction your antenna is facing also even if we did there is still a question of where within that smaller radial area the object is.

<img width="1290" height="400" alt="image" src="https://github.com/user-attachments/assets/dcb6393e-5b2b-4e93-bca2-679a9631d847" />

There are a couple ways we overcome this issue:
1.  ADS-B
2.  Triangulation
3.  Fleet Data

## ADS-B
Automatic Dependent Surveillance-Broadcast (ADSB) is a set of data continuously being updated to give you live information on what government approved objects are in your sky.  We use ADSB as a source of truth to compare the objects we are detecting vs the objects currently passing overhead.

<img width="1163" height="500" alt="image" src="https://github.com/user-attachments/assets/71951bb3-dbd3-4043-b2d2-4a3773817c52" />

A better tuned system will be more accurate and have closer overlap with ADSB for correlation:

<img width="1077" height="600" alt="image" src="https://github.com/user-attachments/assets/daa4694f-9095-49d4-8174-8646f9bd6a6c" />

We can then subtract out the known planes flying by to know if it is more likely to be anomalous.  Note ADSB is not completely comprehensive, some military flights will not be shown. 

## Triangulation With Multiple Nodes
Another option to be able to detect true location in the sky relative to the observing node is by positioning two nodes near enough in direction on the property so detect the object.  These could be both on the property or a node on a neighbor's property a couple miles away.

If they both detect an object then there are two theoretical points where the plane could be.

<img width="526" height="390" alt="image" src="https://github.com/user-attachments/assets/5fcf91ee-19ca-42f3-b3fe-4d47d5b9a510" />

We are then able then able to do some math to interpolate which of the two points the plane is likely at.

## Triangulation with Multiple Towers
We also plan on supporting triangulation with a single surveillance antenna picking up multiple tower reflections to help triangulate.  This is not an option yet but be on the lookout for this in the future!

<img width="928" height="628" alt="image" src="https://github.com/user-attachments/assets/72c9c06e-bc83-483b-a6f3-37e8e99cbc24" />

## Tracker Preview
The final view we currently build at your node is the tracker view.  It is still a work in progress, but the goal of this view is to highlight any objects that have flown through over the last 4 hours.

<img width="1442" height="813" alt="image" src="https://github.com/user-attachments/assets/3e28bbc3-530a-498b-b190-06bd1b0d9d76" />

## Other Controller Views
* Detections in Delay: Detection ranges over time
* Detections in Doppler: Detection dopplers over time
* Detections in Delay Doppler: Range vs Velocity scatter plot
* Spectrum: Reference channel waterfall
* Timing: Processing time per stage

## Theoretical UAP Data
new page to be created