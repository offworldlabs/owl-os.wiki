## Summary
Use this page to:
* Check out known issues
* Learn how to use SDRconnect to find viable signals
* Adjust hardware and software to configure your system to best receive a signals
* Understand node data and run AB comparisons to validate your best system configuration

Disclaimer: some of this information may be wrong due to my own knowledge and I apologize ahead of time and will update this page as best I can as I learn more as well.  Please feel free to shoot me a message at jonathan@offworldlabs.com if I am misstating concepts/ideas here.

Use this information to just purely check the different signals you could use as options in your area or to help root cause why you may not be picking up targets.

## Known Issues - to expand
* My Radar Screen is turning green and crashing
* My system is powered on but not online and not displaying a wifi access point node setup

## Finding a Usable Signal

### Find Theoretical Best Signals
1. Go to https://towers.retina.fm/, Use My Location, and make sure the correct Data Source is selected

<img width="1319" height="600" alt="image" src="https://github.com/user-attachments/assets/5dc06d81-d756-4c4d-8558-cbff48b937ae" />

2. Take note of which systems are rated as Ideal (if none, then use Good).  Prioritize VHF and then UHF.  Save the Callsign, Lat, Long, Altitude, Hz, and expected Rx Power.  It's recommended you save the output of the file somewhere accessible later like in a .txt file, one note, or excel

3. [The FCC](https://www.fcc.gov/media/engineering/dtvmaps) has a good tool to help you figure out towers in your local area and their power output as well

### SDRconnect Mode
To first find strong signals in your area that could be usable you will want to use SDRconnect mode.
1. Confirm you have reference and surveillance antennas plugged in correctly (reference in input 1, surveillance in input 2)
2. Download the SDR Connect software [here](https://www.sdrplay.com/sdrconnect/)
3. Make sure configuration is complete go to your home dashboard, open up the config tab, click Mode: SDRconnect, and hit Apply Changes

<img width="918" height="876" alt="image" src="https://github.com/user-attachments/assets/7b2ea6a2-f99c-43e5-8290-48b25c3591a5" />

4. Figure out the IP address of your Pi by:
   * logging into your router or ISP app and looking up the device IPs currently connected
   * In windows open up command prompt and enter the command: ping owl.local -4, the IP address will then crop up
   * we will add the IP address to the network section of owl.local in the not too distant future
5. In SDRconnect navigate to the "..." button near the wrench at the top, add and name your Remote device anything

<img width="620" height="290" alt="image" src="https://github.com/user-attachments/assets/fd968b48-c64e-44d5-bc0c-46fd263c4ea1" />

6. add the IP address found, add port 50000, and leave everything else.  Make sure to test the connection to make sure it is on the network and detecting it properly.

<img width="528" height="609" alt="image" src="https://github.com/user-attachments/assets/3914b9d5-c274-417d-9c5b-534a1bc3325b" />

7.  At the top left of the screen hit the circular arrow to refresh and then it should detect the connected system, hit the green arrow to run.

<img width="490" height="238" alt="image" src="https://github.com/user-attachments/assets/14dbf67a-057a-4568-badd-66cff5428c8a" />

8.  Click the 2 gears icon at the top left and make sure the sample rate is set to it's 10 MSPS and that the gain is set generally in the middle for now.

<img width="1153" height="596" alt="image" src="https://github.com/user-attachments/assets/f8735a51-6de5-4f6c-9809-8c06c7b2f731" />


### Expected Signals vs Actual
1. Open the reference channel 1 input and center the Hz on one of the Hz from the table you would like to test and make sure the red selected measurement point is also centered on it
2. A strongly received pilot signal will show up with +/-3MHz from the pilot Hz above the noise

<img width="1154" height="536" alt="image" src="https://github.com/user-attachments/assets/a825d9c7-615d-4f97-8984-768e9222ee6f" />

3. You may need to adjust your system in different ways to improve the reception of the pilot signal and then recheck the pilot signal, moving an antenna or cable in a small way can have surprising increases or decreases in signal quality.  Factors that may improve your signal quality are listed in the next sections.  Ideally we are looking for both a strong pilot signal that stands at least >10dB above the noise, a great SNR will be >30dB above
4. If you have tried as much as you can and it does not seem to give you a good pilot signal unfortunately you may not be able to use it, sometimes weird nulls occur even with the best signals. 

## Factors Affecting Signal

### Signal Physics

This is a great introduction for those who want to deep dive the basics of radar  [Video Introductory Series](https://www.youtube.com/watch?v=R70ysC8nWoI&list=PLTJdoUbywVaqtAXGpYdIpRsHBnEhpHe8K&index=2).  They Introduce the basic physics of radar and the wave equation:

<img width="972" height="543" alt="image" src="https://github.com/user-attachments/assets/0aea805f-1231-4569-9f83-eb1f75da9dac" />

Image curtesy of MIT Lincoln Labs

### Signal Propagation
I've tried to break down into 3 sections things affecting signal both in and out of our control: the signal itself, the hardware set up we use to receive it, and the software settings you have available to tweak.

#### Tower Location and Power
Use the [FCC DTV tower finder](https://www.fcc.gov/media/engineering/dtvmaps) to look for transmitters with high power output. Power and distance trade off against each other, so weigh both together: a tower putting out 15 kW from 10 miles away may outperform a 60 kW tower at 40 miles, or vice versa. As a starting point, avoid picking a tower that's too close but there's some wiggle room, so if your first choices aren't working out, a nearby tower is worth testing.

#### Tower Antenna Direction
Use [FCCInfo](https://www.fccinfo.com/cmdpro.php?New=New+Search) to determine antenna direction, it shows the transmitter's antenna power direction, this can greatly affect how much power is sent your direction for your reference or for the target area.

<img width="416" height="372" alt="image" src="https://github.com/user-attachments/assets/9d9c98f9-f7f3-4d46-b85e-4502f98906c1" />

#### VHF, UHF, FM Reflectivity
VHF and FM (FM ~100 MHz and VHF ~200 MHz, wavelengths of ~1.5–3 m) diffract around and penetrate obstacles well, so they bend past buildings and pass through trees with little loss and refract/duct through the atmosphere to reach well beyond line-of-sight — but their long wavelength reflects only weakly off small or building-sized structures. 

UHF (~500 MHz, ~0.6 m) reflects strongly off buildings and aircraft, giving cleaner, sharper target echoes at short range, but foliage absorbs and scatters it heavily (leaves and branches approach its wavelength) and it propagates largely line-of-sight, so at long range terrain and trees shadow it far more than FM/VHF. Net: UHF wins on short-range (~0-40km) target reflectivity and resolution, while FM/VHF win on long-range (>40km) coverage because they diffract around clutter and duct over the horizon rather than reflecting or being blocked by it.

FM's main weakness as an illuminator is its content-dependent signal: transmitted bandwidth follows the program audio, so range resolution sharpens during loud, complex music but collapses during speech or quiet passages — detection quality fluctuates with whatever's on air. Its narrow bandwidth also gives coarse range resolution at best, and the long ~3 m wavelength reflects only weakly off aircraft.

Our goal is to capture targets as far away as possible with the system which is why VHF is preferred when possible

#### Weather
Weather barely affects passive bistatic radar at FM/VHF/UHF rain, snow, and cloud attenuation are negligible since the wavelengths dwarf raindrops. The real weather factor is atmospheric refractivity: temperature/humidity gradients and ducting (over water or in inversions) bend signals, cause multipath, and can worsen your Direct Path Interference (DPI).

### Hardware Set Up
#### Chosen Reference and Surveillance Antennas
Within the possible options of antennas that could pick up the frequency you are interested in there are many varieties, some better than others depending on your situation:
* [Telescopic Antenna](https://www.amazon.com/sspa/click?ie=UTF8&spc=MTo2MzEyNzM2OTIwNjA2ODY3OjE3ODQ2NTYzNDA6c3BfbXRmOjIwMDA4OTY1NDY4MDE1MTo6MDo6&url=%2FPOBADY-Sections-Telescopic-Connector-Replacement%2Fdp%2FB09BVNK7WV%2Fref%3Dsr_1_9_sspa%3Fcrid%3D1AU1COCHW5DZM%26dib%3DeyJ2IjoiMSJ9.cnxGRTSqp2_xyrZT9aey7IU1QKqW7CzaDBlru8zgRtnRWKLkvXIkFNXjjJABQN3IDFPA4S4w9QRfhEXBaMuJwepA6Zzp-P1_dIloKjPGMK9xwi6vQfsgWdN4Yen2TJyHpXlYRM17sJEq6izyXtcJ9NaEvXuCJKYLfWciEz-XSBEUNF5gi5qU4oB7_ywWozt0ry-UsV-0BqUfjOCAHrkAp-9a51KTyfq9dRjugS-tTF4.hqooXifHdkXMRRNyy7XDv0V3wmOr2nhNGmjeLXfXVHI%26dib_tag%3Dse%26keywords%3Dadjustable%2Bantenna%26qid%3D1784656340%26sprefix%3Dadjustable%2Bantenna%252Caps%252C162%26sr%3D8-9-spons%26sp_csd%3Dd2lkZ2V0TmFtZT1zcF9tdGY%26psc%3D1) very cheap, close range, very wide view, single Hz
* [TV Antenna 1](https://www.newark.com/multicomp-pro/mp011355/tv-antenna-uhf-vhf-470-862mhz/dp/67AK8810) cheap, close range, dual Hz, wide view
* [TV Antenna 2](https://www.newark.com/stellar-labs/30-2440/vhf-uhf-hdtv-60-mile-fringe-yagi/dp/88W2140) dual middle cost, middle everything, narrowest beamwidth
* [TV Antenna 3](https://www.newark.com/multicomp-pro/mp008588/tv-antenna-vhf-uhf-1-31m-length/dp/72AJ8358) dual longer distance, built in amplifier, narrow
There are also antennas that specialize in only receiving VHF or only UHF, but getting one capable of both VHF and UHF is recommended to give you more versatility when finding a tower.

#### Antenna Height
Mounting antennas as high as possible extends your radio horizon and gives a clearer line of sight over houses, trees, and terrain that would otherwise block or shadow both the transmitter signal and target returns. Height also lifts the antenna above nearby ground clutter and surface-level multipath, improving your signal-to-clutter ratio and letting you detect lower and more distant targets.

#### Location and Direction of Antenna
Antenna placement strongly affects performance. Outdoor mounting is strongly preferred over indoor, since walls, roofing, and wiring attenuate and reflect signals, adding clutter and reducing sensitivity. 

Surrounding terrain and obstructions matter: houses, buildings, mountains, and dense trees can block, shadow, or reflect the signals you're trying to receive, so a clear, elevated line of sight toward your transmitter and target airspace is ideal. 

Keep each antenna at least 3–4 ft away from any neighboring antennas to minimize mutual coupling and cross-interference, which can degrade isolation between your reference and surveillance channels.

For VHF tilt the surveillance antenna upward, roughly ~30° above the horizon, so its main beam looks into the airspace where targets actually are rather than along the ground—this lifts the pattern toward aircraft and higher-altitude objects while steering its lower edge away from ground clutter, buildings, and the surface-skimming direct-path signal, improving your signal-to-clutter ratio.  It has a wide enough beamwidth usually this will cover the majority of the sky.

For UHF choose the tilt deliberately for the range/altitude row you most care about:
<html xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/jonfr/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/jonfr/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
-->
</head>

<body link="#0563C1" vlink="#954F72">


Tilt (deg) | Range to 1 km target (km) | Range to 3 km target (km) | Range to 10 km target (km)
-- | -- | -- | --
5 | 11 | 34 | 114
10 | 6 | 17 | 57
15 | 4 | 11 | 37
20 | 3 | 8 | 27
30 | 2 | 5 | 17
45 | 1 | 3 | 10
60 | 1 | 2 | 6

</body>

</html>


#### Transmitter, Receiver, and Target Geometry
Depending on where the antenna is and which direction it is facing it will affect where you should point your antenna to get the strongest reflections.  In an ideal situation you would want to point your surveillance antenna broadside to a point on a perpendicular line to the baseline and in an area with strong signal probably as close to the azimuth as possible.

**Example 1**

In the case of living on the edge of the antenna's signal there is likely a single area of strongest reflections.  As mentioned above draw an imaginary line perpendicular to the baseline and find where it lines up with the azimuth of the signal best, this will likely be your area of strongest reflection reception.

<img width="1174" height="650" alt="image" src="https://github.com/user-attachments/assets/76f0fe3c-8014-4375-88b1-a72f098dbe55" />

Your antennas would probably need to look something like this:

<img width="773" height="741" alt="image" src="https://github.com/user-attachments/assets/3f9786aa-e551-4a9f-8163-d2252312554d" />

**Example 2**

If your node is directly in the path of the transmitter azimuth you likely have two strong areas of reflection you can use.  Just make sure not to point your surveillance toward the transmitter itself as it will interfere with your target signals

<img width="1263" height="751" alt="image" src="https://github.com/user-attachments/assets/7148c070-db31-4b79-a194-104a234afa25" />

**Example 3**

Living on the side away from the antenna azimuth you likely still have two points to choose from but they will be weaker than if the node was within the area of signal transmission

<img width="1286" height="722" alt="image" src="https://github.com/user-attachments/assets/6961b04a-b722-427f-9fca-93d71ceffc1e" />

It is also best to point your surveillance antenna away from the transmitting station as much as possible as most antennas have attenuated signal from the rear of the antenna and increase gain from the front, this helps separate the targets signal power relative to the originally transmitted signal.  This means there can be some tradeoff to trying to point it toward the perpendicular of the baseline vs pointing it away from the transmitting signal, it takes experimenting to find the best SNR.

<img width="788" height="743" alt="image" src="https://github.com/user-attachments/assets/ecad2294-3cfa-486b-8c4c-e288a1c97223" />

#### Antenna Polarization
You're local tower will also have a polarization associated with it, you should try to match the reference to the transmitting tower's polarization.  

<img width="1028" height="513" alt="image" src="https://github.com/user-attachments/assets/2702e349-27bf-4c76-ab48-b0d3fda456d7" />

Rotate the surveillance antenna through vertical, horizontal, and several slant angles, logging the DPI ridge level at each while watching target returns. Since the Tx is likely vertical, full cross-pol (horizontal) suppresses DPI most but also kills target signal—so the best setting is usually a slant compromise, not a clean 90°, where the DPI ridge bottoms out without gutting sensitivity.

#### Cabling Length and Losses - to update
Cable Type RG6 vs RG11
Ferrite Noise

#### Outdoor Option - to update
#### Amplifier Optional - to update

### Software Configuration Settings - to update
#### Reconfirm - to update
configuration settings are as intended for the tower signal you are trying to use.  Confirm Center Hz, Lat, Long, and Altitude are all correctly set.
#### Reference Gain Reduction - to update
#### Surveillance Gain Reduction - to update
#### Low Noise Amplifier State - to update

<img width="861" height="870" alt="image" src="https://github.com/user-attachments/assets/e94799bc-01c6-439f-ab1c-0890e9f41a35" />



## Comparing Trace Results - to expand section
Once you have confirmed signals you know are viable for use you will probably need to do some AB testing.  For each frequency you are interested in you will need to set up your hardware in the correct configuration to best receive the signal and detect anomalies (see Hardware Set Up section below for more on this) and the correct configuration settings set to measure it (see Software Configuration section below for more).  

To do this you will have to understand the data the node creates and what better vs worse data will look like.

### Node Trace Data - to expand section

### AB Testing with Node Trace Data - to expand section
