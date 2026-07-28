## Summary
The goal of this page is to explain the type of data being collected on your node and how it correlates to real objects in the sky.

**Key Views Discussed:**
* Radar and 10s Max Hold
* ADS-B
* Tracker Preview

You can access all of these views from [[your node](http://owl.local/)](http://owl.local/).

## The Basics
What is bistatic radar? Hopefully you've read some of the basics on [[our website](https://retina.fm/)](https://retina.fm/). This diagram from our site shows a basic picture of what's happening:

<img width="455" height="413" alt="image" src="https://github.com/user-attachments/assets/a41f6e98-022c-4bab-ad82-f717ff5b3ed6" />

Hopefully you've chosen an antenna and frequency such that your system can now detect signatures in the sky. To detect an object, your reference antenna picks up the baseline pilot signal directly from the transmitter, and the system compares it against the surveillance antenna, which picks up reflections of that same signal off nearby objects. A moving object shifts the frequency of its reflection slightly due to the [[Doppler Effect](https://www.youtube.com/watch?v=Ur3F-JLdq_Q)](https://www.youtube.com/watch?v=Ur3F-JLdq_Q). By cross-correlating the two channels, we can measure two things: the object's range (from the time delay between the direct signal and the reflection) and its relative velocity (from the Doppler frequency shift).

Doppler shift example:

<img width="1107" height="500" alt="image" src="https://github.com/user-attachments/assets/2d49e4dd-9087-4387-ad95-414a2a6f0d6d" />

The output of those measurements is shown in the Passive Radar live data plot.

## Radar and 10s Max Hold
The Passive Radar live data output plot is an instantaneous snapshot of the reflections that stand out with a strong signal-to-noise ratio relative to the baseline pilot signal. Rather than plotting absolute frequency, we plot the Doppler shift in Hz relative to the baseline signal. We also calculate the extra time it takes the reflected signal to travel from the object to the surveillance antenna, which gives us range in kilometers.

So if you're using a 200 MHz signal, the Doppler shift is measured relative to that 200 MHz carrier, up to about ±300 Hz. In other words, a single instantaneous detection might show a Doppler shift of +84 Hz (i.e. 200,000,084 Hz) and a range of 10 km, which is then plotted on the graph.

<img width="1128" height="400" alt="image" src="https://github.com/user-attachments/assets/2196e2b0-3f3b-4723-ade3-ac369b77deb4" />

To take the visualization a step further, we don't just want a single instant in time — we want a 10s window of detections so we can see the flight path of an object. That's what a 10s max hold plot gives you a picture of.

<img width="1369" height="500" alt="image" src="https://github.com/user-attachments/assets/ac2b1825-67cc-410c-91b5-a722900e4f58" />

Imagine [[a car driving past you](https://www.youtube.com/watch?v=P8wx2ckyENk)](https://www.youtube.com/watch?v=P8wx2ckyENk). As it approaches, you hear its horn at a higher pitch because the sound waves are compressed — this puts the car in the 0 to +300 Hz upper half of the Doppler map. At its closest point of approach (CPA), the track crosses the 0 Hz line. As it drives away, the pitch drops because the waves are stretched, which puts it in the 0 to -300 Hz lower half of the map.

<img width="1283" height="400" alt="image" src="https://github.com/user-attachments/assets/b69af58c-1ab0-4f7b-86d5-d60bfdaea87b" />

One limitation of a bistatic passive radar system is that it doesn't tell you the object's location on a map — only its range and speed. So when you see a detection, the object could be anywhere along a circle of that range around your node location.

<img width="1305" height="400" alt="image" src="https://github.com/user-attachments/assets/77b8bf35-4ee0-4154-9d47-0663c9382554" />

In reality your antenna is probably directional, with a certain cone of detection, so you don't have to worry about the full circle around your location. Two caveats: we currently don't account for which direction your antenna is facing, and even if we did, there's still the question of where within that narrower arc the object actually is.

<img width="1290" height="400" alt="image" src="https://github.com/user-attachments/assets/dcb6393e-5b2b-4e93-bca2-679a9631d847" />

There are a few ways we work around this:
1. ADS-B
2. Triangulation
3. Fleet Data

## ADS-B
Automatic Dependent Surveillance–Broadcast (ADS-B) is a continuously updated data feed that gives you live information on cooperative, transponder-equipped aircraft in your sky. We use ADS-B as a source of truth to compare the objects we detect against the aircraft currently passing overhead.

<img width="1163" height="500" alt="image" src="https://github.com/user-attachments/assets/71951bb3-dbd3-4043-b2d2-4a3773817c52" />

A better-tuned system will be more accurate and show closer overlap with ADS-B for correlation:

<img width="1077" height="600" alt="image" src="https://github.com/user-attachments/assets/daa4694f-9095-49d4-8174-8646f9bd6a6c" />

We can then subtract out the known aircraft to judge whether a detection is more likely to be anomalous. Note that ADS-B is not completely comprehensive — some military flights won't appear.

## Triangulation With Multiple Nodes
Another way to pin down an object's true location relative to the observing node is to position two nodes close enough in pointing direction that both can detect the same object. These could both be on your property, or one could be on a neighbor's property a couple of miles away.

If they both detect an object, there are two theoretical points where it could be.

<img width="526" height="390" alt="image" src="https://github.com/user-attachments/assets/5fcf91ee-19ca-42f3-b3fe-4d47d5b9a510" />

We can then do some math to interpolate which of the two points the object is most likely at.

## Triangulation with Multiple Towers
We also plan to support triangulation using a single surveillance antenna picking up reflections from multiple towers. This isn't available yet, but keep an eye out for it in the future!

<img width="928" height="628" alt="image" src="https://github.com/user-attachments/assets/72c9c06e-bc83-483b-a6f3-37e8e99cbc24" />

## Tracker Preview
The final view we currently build at your node is the tracker view. It's still a work in progress, but the goal of this view is to highlight any objects that have flown overhead in the last 4 hours.

<img width="1442" height="500" alt="image" src="https://github.com/user-attachments/assets/3e28bbc3-530a-498b-b190-06bd1b0d9d76" />

## Other Controller Views
* Detections in Delay: Detection ranges over time
* Detections in Doppler: Detection Dopplers over time
* Detections in Delay-Doppler: Range vs. velocity scatter plot
* Spectrum: Reference channel waterfall
* Timing: Processing time per stage

## Theoretical UAP Data
New page to be created.