## Summary
The goal of this page is to explain the type of data being collected on your node and how that correlates to real objects in the sky

Key Views:
* Radar and 10s Max Hold
* ADSB
* Tracker Preview

## The Basics
What is bistatic radar? Hopefully you have read some of the basics from [our website](https://retina.fm/), here is a basic image of what is happening:

<img width="455" height="413" alt="image" src="https://github.com/user-attachments/assets/a41f6e98-022c-4bab-ad82-f717ff5b3ed6" />

You have chosen an antenna and frequency for your node to use to detect ariel phenomena.  To detect an object in the sky your reference antenna detects the baseline pilot signal and then compares it to the surveillance antenna picking up any reflections of that original signal off of nearby objects which will have a slight difference in phase due to the [Doppler Effect](https://www.youtube.com/watch?v=Ur3F-JLdq_Q).  We can then calculate relative distance based on the phase difference being seen.

The output of those differences in phase detection are shown in the Passive Radar live data plot

## Radar and 10s Max Hold
The Passive Radar live data output plot is an instantaneous snapshot of the different reflections received compared to the baseline pilot signal:

<img width="1901" height="600" alt="image" src="https://github.com/user-attachments/assets/49eab71b-a78c-4a21-ab4f-d469e7a327a4" />



<img width="1904" height="600" alt="image" src="https://github.com/user-attachments/assets/0c024eec-bfbe-4a29-9cc9-9ace660db63f" />


## ADSB

## Ariel Object Correlation With Examples

why we want multiple systems for cross correlation

## Tracker Preview

## Other Controller Views
* Detections in Delay
* Detections in Doppler
* Detections in Delay Doppler
* Spectrum
* Timing

## Server Data