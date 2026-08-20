## Summary
Use this page to:
* Check out known issues
* Learn how to use SDRconnect to find viable signals
* Adjust hardware and software to configure your system to best receive a signal
* Understand node data and run A/B comparisons to validate your best system configuration
Disclaimer: some of this information may be wrong due to the limits of my own knowledge, and I apologize ahead of time. I will update this page as best I can as I learn more. Please feel free to shoot me a message at jonathan@offworldlabs.com if I am misstating any concepts or ideas here.
 
Use this information either to purely check the different signals you could use as options in your area, or to help root-cause why you may not be picking up targets.
 
**Known Issues**
 
To check out a list of the known issues, see [this page](https://github.com/offworldlabs/owl-os/wiki/5-Known-Issues).
 
## Finding a Usable Signal
### Find Theoretical Best Signals
1. Go to https://towers.retina.fm/, use My Location, and make sure the correct Data Source is selected.

<img width="1319" height="600" alt="image" src="https://github.com/user-attachments/assets/5dc06d81-d756-4c4d-8558-cbff48b937ae" />

2. Take note of which stations are rated as Ideal (if none, then use Good). Prioritize VHF, then UHF. Save the Callsign, Lat, Long, Altitude, frequency, and expected Rx Power. It's recommended you save this output somewhere accessible for later, like a .txt file, OneNote, or Excel.
3. [The FCC](https://www.fcc.gov/media/engineering/dtvmaps) also has a good tool to help you figure out towers in your local area and their power output.

### SDRconnect Mode
To first find strong signals in your area that could be usable, you will want to use SDRconnect mode.
 
1. Confirm you have reference and surveillance antennas plugged in correctly (reference in input 1, surveillance in input 2).
2. Download the SDRconnect software [here](https://www.sdrplay.com/sdrconnect/).
3. Make sure configuration is complete, then go to your home dashboard, open the config tab, click Mode: SDRconnect, and hit Apply Changes.

<img width="918" height="876" alt="image" src="https://github.com/user-attachments/assets/7b2ea6a2-f99c-43e5-8290-48b25c3591a5" />

4. In SDRconnect, navigate to the "..." button near the wrench at the top, then add and name your Remote device anything you like.

<img width="620" height="290" alt="image" src="https://github.com/user-attachments/assets/fd968b48-c64e-44d5-bc0c-46fd263c4ea1" />

5. Add the IP address you found, add port 50000, and leave everything else as-is. Make sure to test the connection to confirm it is on the network and being detected properly.

<img width="509" height="619" alt="image" src="https://github.com/user-attachments/assets/5e1641e9-5ee1-4a99-b2df-5e2a14f5e03a" />

6. At the top left of the screen, hit the circular arrow to refresh. It should then detect the connected system; hit the green arrow to run.

<img width="490" height="238" alt="image" src="https://github.com/user-attachments/assets/14dbf67a-057a-4568-badd-66cff5428c8a" />

7. Click the two-gears icon at the top left and make sure the sample rate is set to 10 MSPS and that the gain is set generally in the middle for now.

<img width="1153" height="500" alt="image" src="https://github.com/user-attachments/assets/f8735a51-6de5-4f6c-9809-8c06c7b2f731" />

### Expected Signals vs. Actual
1. Open the reference channel (input 1) and center the display on one of the frequencies from the table you would like to test, making sure the red selected measurement point is also centered on it.
2. A strongly received pilot signal will show up as a band roughly ±3 MHz wide (≈6 MHz total, the width of a TV channel) around the pilot frequency, rising above the noise.

<img width="1154" height="450" alt="image" src="https://github.com/user-attachments/assets/a825d9c7-615d-4f97-8984-768e9222ee6f" />

3. You may need to adjust your system in different ways to improve the reception of the pilot signal, then recheck it — moving an antenna or cable even a small amount can cause surprising increases or decreases in signal quality. Factors that may improve your signal quality are listed in the next sections. Ideally we are looking for a strong pilot signal that stands at least >10 dB above the noise; a great SNR will be >30 dB above.
4. If you have tried as much as you can and it still does not give you a good pilot signal, unfortunately you may not be able to use it. Sometimes weird nulls occur even with the best signals.

## Factors Affecting Signal

### Signal Physics
This is a great introduction for those who want to deep-dive the basics of radar: [Video Introductory Series](https://www.youtube.com/watch?v=R70ysC8nWoI&list=PLTJdoUbywVaqtAXGpYdIpRsHBnEhpHe8K&index=2). It introduces the basic physics of radar and the wave equation:
 
<img width="972" height="543" alt="image" src="https://github.com/user-attachments/assets/0aea805f-1231-4569-9f83-eb1f75da9dac" />
Image courtesy of MIT Lincoln Laboratory
 
### Signal Propagation
I've broken the factors affecting signal, both in and out of our control, into three sections: the signal itself, the hardware setup we use to receive it, and the software settings you have available to tweak.
 
#### Tower Location and Power
Use the [FCC DTV tower finder](https://www.fcc.gov/media/engineering/dtvmaps) to look for transmitters with high power output. Power and distance trade off against each other, so weigh both together: a tower putting out 15 kW from 10 miles away may outperform a 60 kW tower at 40 miles, or vice versa. As a starting point, avoid picking a tower that's too close — but there's some wiggle room, so if your first choices aren't working out, a nearby tower is worth testing.
 
#### Tower Antenna Direction
Use [FCCInfo](https://www.fccinfo.com/cmdpro.php?New=New+Search) to determine antenna direction. It shows the transmitter's antenna power direction, which can greatly affect how much power is sent your way — either for your reference or for the target area.
 
<img width="416" height="372" alt="image" src="https://github.com/user-attachments/assets/9d9c98f9-f7f3-4d46-b85e-4502f98906c1" />

#### VHF, UHF, FM Reflectivity
VHF and FM (FM ~100 MHz and VHF ~200 MHz, wavelengths of ~1.5–3 m) diffract around and penetrate obstacles well, so they bend past buildings and pass through trees with little loss, and they refract/duct through the atmosphere to reach well beyond line-of-sight — but their long wavelength reflects only weakly off small or building-sized structures.
 
UHF (~500 MHz, ~0.6 m) reflects strongly off buildings and aircraft, giving cleaner, sharper target echoes at short range, but foliage absorbs and scatters it heavily (leaves and branches approach its wavelength) and it propagates largely line-of-sight, so at long range terrain and trees shadow it far more than FM/VHF. Net: UHF wins on short-range (~0-40 km) target reflectivity and resolution, while FM/VHF win on long-range (>40 km) coverage because they diffract around clutter and duct over the horizon rather than reflecting or being blocked by it.
 
FM's main weakness as an illuminator is its content-dependent signal: transmitted bandwidth follows the program audio, so range resolution sharpens during loud, complex music but collapses during speech or quiet passages — detection quality fluctuates with whatever's on air. Its narrow bandwidth also gives coarse range resolution at best, and the long ~3 m wavelength reflects only weakly off aircraft.
 
Our goal is to capture targets as far away as possible, which is why VHF is preferred when possible.
 
#### Weather
Weather barely affects passive bistatic radar at FM/VHF/UHF: rain, snow, and cloud attenuation are negligible since the wavelengths dwarf raindrops. The real weather factor is atmospheric refractivity: temperature/humidity gradients and ducting (over water or in inversions) bend signals, cause multipath, and can worsen your Direct Path Interference (DPI).
 
### Hardware Setup
#### Chosen Reference and Surveillance Antennas
Within the possible options of antennas that could pick up the frequency you are interested in, there are many varieties, some better than others depending on your situation. 

A combo VHF/UHF antenna gives you more flexibility in tower choices but is not going to be as clean a signal. If you are sure of your best tower to use commit to that specific tower and frequency, a dedicated single-band antenna matched to it gives you more gain and a cleaner beam with better rear rejection which helps pull weak targets out of the noise and null out direct-path interference from the tower behind you.

**Telescoping Antennas**

Can be used to figure out what signals are best being received before you commit to an antenna.  Also can be used for reference if the signal is really strong.
 * [Telescoping Antenna](https://www.amazon.com/sspa/click?ie=UTF8&spc=MTo2MzEyNzM2OTIwNjA2ODY3OjE3ODQ2NTYzNDA6c3BfbXRmOjIwMDA4OTY1NDY4MDE1MTo6MDo6&url=%2FPOBADY-Sections-Telescopic-Connector-Replacement%2Fdp%2FB09BVNK7WV%2Fref%3Dsr_1_9_sspa%3Fcrid%3D1AU1COCHW5DZM%26dib%3DeyJ2IjoiMSJ9.cnxGRTSqp2_xyrZT9aey7IU1QKqW7CzaDBlru8zgRtnRWKLkvXIkFNXjjJABQN3IDFPA4S4w9QRfhEXBaMuJwepA6Zzp-P1_dIloKjPGMK9xwi6vQfsgWdN4Yen2TJyHpXlYRM17sJEq6izyXtcJ9NaEvXuCJKYLfWciEz-XSBEUNF5gi5qU4oB7_ywWozt0ry-UsV-0BqUfjOCAHrkAp-9a51KTyfq9dRjugS-tTF4.hqooXifHdkXMRRNyy7XDv0V3wmOr2nhNGmjeLXfXVHI%26dib_tag%3Dse%26keywords%3Dadjustable%2Bantenna%26qid%3D1784656340%26sprefix%3Dadjustable%2Bantenna%252Caps%252C162%26sr%3D8-9-spons%26sp_csd%3Dd2lkZ2V0TmFtZT1zcF9tdGY%26psc%3D1)

**VHF Antennas**

If a tower is close enough to you with enough power this is the preferred choice
* [VHF Antenna 1](https://www.newark.com/stellar-labs/30-2476/deep-fringe-directional-antenna/dp/71Y5462)
* [VHF Antenna 2](https://www.solidsignal.com/Televes-High-VHF-Antenna-106501)

**UHF Antennas**
* [UHF Antenna 1](https://summitsource.com/lava-a230-outdoor-hdtv-antenna-uhf-high-gain-18-db-swr-ya-gi-designed-high-performance-hdtv-terrestrial-heavy-duty-outdoor-antenna-for-digital-local-tv-reception-aerial-system-red-zone-part-a230/)
* [UHF Antenna 2](https://www.nesselectronics.com/products/antennas-direct-91xg-uhf-only-antenna-ch-14-50-93?srsltid=AfmBOoqFtSbmewGyD4ntBsUX4Gy60IXS2Jfxx7yPQWkH2EEZZ1oT6CH9)

**VHF/UHF Combo Antennas**
* [Combo Antenna 1](https://www.newark.com/multicomp-pro/mp011355/tv-antenna-uhf-vhf-470-862mhz/dp/67AK8810)
* [Combo Antenna 2](https://www.newark.com/stellar-labs/30-2440/vhf-uhf-hdtv-60-mile-fringe-yagi/dp/88W2140) 

#### Antenna Height
Mounting antennas as high as possible extends your radio horizon and gives a clearer line of sight over houses, trees, and terrain that would otherwise block or shadow both the transmitter signal and target returns. Height also lifts the antenna above nearby ground clutter and surface-level multipath, improving your signal-to-clutter ratio and letting you detect lower and more distant targets.
 
#### Location and Direction of Antenna
Antenna placement strongly affects performance. Outdoor mounting is strongly preferred over indoor, since walls, roofing, and wiring attenuate and reflect signals, adding clutter and reducing sensitivity.
 
Surrounding terrain and obstructions matter: houses, buildings, mountains, and dense trees can block, shadow, or reflect the signals you're trying to receive, so a clear, elevated line of sight toward your transmitter and target airspace is ideal.
 
Keep each antenna at least 3–4 ft away from any neighboring antennas to minimize mutual coupling and cross-interference, which can degrade isolation between your reference and surveillance channels.
 
For VHF, tilt the surveillance antenna upward, roughly 30° above the horizon, so its main beam looks into the airspace where targets actually are rather than along the ground — this lifts the pattern toward aircraft and higher-altitude objects while steering its lower edge away from ground clutter, buildings, and the surface-skimming direct-path signal, improving your signal-to-clutter ratio. Its beamwidth is usually wide enough to cover the majority of the sky.
 
For UHF, choose the tilt deliberately for the range/altitude row you most care about:
 
| Tilt (deg) | Range to 1 km target (km) | Range to 3 km target (km) | Range to 10 km target (km) |
| --- | --- | --- | --- |
| 5 | 11 | 34 | 114 |
| 10 | 6 | 17 | 57 |
| 15 | 4 | 11 | 37 |
| 20 | 3 | 8 | 27 |
| 30 | 2 | 5 | 17 |
| 45 | 1 | 3 | 10 |
| 60 | 1 | 2 | 6 |
 
#### Transmitter, Receiver, and Target Geometry
Depending on where the antenna is and which direction it is facing, it will affect where you should point your antenna to get the strongest reflections. In an ideal situation you would point your surveillance antenna broadside to a point on a line perpendicular to the baseline, in an area with strong signal — probably as close to the azimuth as possible.
 
**Example 1**
 
In the case of living on the edge of the antenna's signal, there is likely a single area of strongest reflections. As mentioned above, draw an imaginary line perpendicular to the baseline and find where it lines up best with the azimuth of the signal; this will likely be your area of strongest reflection reception.
 
<img width="1174" height="500" alt="image" src="https://github.com/user-attachments/assets/76f0fe3c-8014-4375-88b1-a72f098dbe55" />

Your antennas would probably need to look something like this:
 
<img width="773" height="650" alt="image" src="https://github.com/user-attachments/assets/3f9786aa-e551-4a9f-8163-d2252312554d" />

**Example 2**
 
If your node is directly in the path of the transmitter azimuth, you likely have two strong areas of reflection you can use. Just make sure not to point your surveillance antenna toward the transmitter itself, as it will interfere with your target signals.
 
<img width="1263" height="600" alt="image" src="https://github.com/user-attachments/assets/7148c070-db31-4b79-a194-104a234afa25" />

**Example 3**
 
Living on the side away from the antenna azimuth, you likely still have two points to choose from, but they will be weaker than if the node were within the area of signal transmission.
 
<img width="1286" height="600" alt="image" src="https://github.com/user-attachments/assets/6961b04a-b722-427f-9fca-93d71ceffc1e" />


It is also best to point your surveillance antenna away from the transmitting station as much as possible, as most antennas attenuate signal from the rear and increase gain from the front; this helps separate the target's signal power from the originally transmitted signal. This means there can be some tradeoff between pointing toward the perpendicular of the baseline vs. pointing away from the transmitting signal — it takes experimenting to find the best SNR.
 
<img width="788" height="550" alt="image" src="https://github.com/user-attachments/assets/ecad2294-3cfa-486b-8c4c-e288a1c97223" />

#### Antenna Polarization
Your local tower will also have a polarization associated with it; you should try to match your reference antenna to the transmitting tower's polarization.
 
<img width="1028" height="513" alt="image" src="https://github.com/user-attachments/assets/2702e349-27bf-4c76-ab48-b0d3fda456d7" />

Rotate the surveillance antenna through vertical, horizontal, and several slant angles, logging the DPI ridge level at each while watching target returns. Since the Tx is likely vertical, full cross-pol (horizontal) suppresses DPI most but also kills target signal — so the best setting is usually a slant compromise, not a clean 90°, where the DPI ridge bottoms out without gutting sensitivity.
 
#### Cable, Length, and Losses
To reduce noise in your cable set up there are a couple of recommendations:
* You can use whatever cable you choose to run to antennas, but it is recommended you use low loss cabling.  In the case of Coax RG6 is usable but will have loss compared to RG11.
* It is also very important to reduce the length of your antenna cables as much as possible to reduce signal attenuation. Keep the distance from the SDR to your antenna as tight as possible.
* Use ferrites or a balun on at least the RSPduo side of the cable to reduce [common mode noise](https://en.wikipedia.org/wiki/Common-mode_signal). To install a ferrite, run the coax through the ferrite core, then loop it back around once or twice through the core again for a total of 2-3 passes before connecting the coax.
* It is also recommended to install ferrites or a balun on the antenna connection side of the coax for further noise removal.

Ferrites on the SDR side of surv and ref coax cables:

<img width="452" height="539" alt="image" src="https://github.com/user-attachments/assets/dd143a35-7b2e-4d69-b5ca-d052cb28534e" />

Balun

<img width="610" height="517" alt="image" src="https://github.com/user-attachments/assets/df522bc4-52d2-4506-949c-ee07f8b44a26" />

#### Outdoor Option
The system can also be mounted outdoors to help further reduce coax length by mounting the system as close to the antenna as possible. You will need to drill holes for the 2 antenna cables as well as the power cable. 
* If you plan on connecting your system over Wifi make sure the box is at least partially plastic so that wifi signals can penetrate.  
* You can also use Power over Ethernet (PoE) with a full metal box, but you will still need a PoE adapter for your Pi as well as from a power source.  This is currently an untested option so please proceed with caution.
 
#### Amplifier
In certain cases if you are still getting a weak signal an amplifier is an optional addition for your system.  If your cable run is too lossy or your incoming signal is too weak this is an option, but it is best to exhaust the many other options listed on this page before doing this as we have not identified amplifiers that have been very helpful for this project yet.
 
### Software Configuration Settings
We recommend you try the autocalibrate option first to get a sense of the ballpark values that your LNA and Gain settings should be set to before you try adjusting anything manually.

It is also best if decide to manually change your settings to make sure your Bandwidth Number = 0 to get best results for your detections.

The goal in auto calibrate and manually calibrating yourself is to get your reference and surveillance settings to be as high as possible without crossing 0dBFS, this typically means with variation in signal strength depending on the day you probably want to aim for about -10dBFS on each channel to get as high as possible without risk of overloading.  If the signal overloads it will no longer detect aerial objects.

#### Low Noise Amplifier State 
This is a gain setting that as you decrease from 9 down to 1 will non-linearly increase the gains on both your reference and surveillance antennas.  This should be chosen first before working with the finer Reference and Surveillance gain reduction settings.

LNA should be set as high as possible without passing -10dBFS on both channels.  Once you have this as high as possible feel free to then adjust reference and gain reduction.

#### Reference and Surveillance Gain Reduction
These are finer gain adjustments intended for each channel independently.  It's about a 1:1 ratio of change as opposed to LNA being non-linear, so if you adjust reference down from 59 to 58 expect dBFS to increase by about +1.  

If you decide to go higher or lower than -10dBFS it is also recommended that you try to keep Reference and Surveillance at similar dBFS levels as the algorithm performs better this way.

## Comparing Trace Results
Once you have set your system up up and can confirm you are seeing tracks on the radar and 10s max hold plots you can leave it and come back in 4 hours to review the tracker preview plot.  

One of the easier ways to validate if a new setup you have is working better than your previous setups is do an AB comparison of Tracker Preview plots.  First allow the system to run for 4 hours, take a screenshot of the tracker preview.  Then move to the new configuration settings, allow it to run for 4 hours, and compare their results, the one with more tracks is likely better.

When first testing your system it may look like this:

<img width="1442" height="400" alt="image" src="https://github.com/user-attachments/assets/a26e1213-f9e2-476b-9212-4b57fb0d22c0" />

and with some adjustments can then look like this:

<img width="1347" height="307" alt="image" src="https://github.com/user-attachments/assets/c0e62974-15e1-486c-922f-e3b5e583cdcd" />

Do not underestimate the power of configuring your system properly physically or through software! (These are direct screenshots of the improvements of my system as I learned)

It is good to note that there is a chance less flights did go by during one period rather than another so it is best to compare similar times of day (12-4pm tuesday vs 12-4pm wednesday) to have the best chance of having similar flights that go by over the 4 hour period.

## Minimum SNR
If you aren't seeing tracks of some planes going by you can decrease the Minimum SNR value in the Retina Tracker section which sets the threshold for what is considered a detection.

You have way too much noise you can raise the minimum SNR value to filter out what is probably noise.