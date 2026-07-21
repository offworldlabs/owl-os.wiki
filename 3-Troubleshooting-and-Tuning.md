## Summary
Use this section to learn to open up SDRconnect, review the signals you are best receiving, configure your system to that signal, understand factors that may affect signal.  Use this information to just purely check the different signals you could use as options in your area or to help root cause why you may not be picking up targets.

## Find Theoretical Best Signals
1. Go to https://towers.retina.fm/, Use My Location, and make sure the correct Data Source is selected

<img width="1319" height="833" alt="image" src="https://github.com/user-attachments/assets/5dc06d81-d756-4c4d-8558-cbff48b937ae" />

2. Take note of which systems are rated as Ideal (if none, then use Good).  Prioritize VHF and then UHF.  Save the Callsign, Lat, Long, Altitude, Hz, and expected Rx Power.  It's recommended you save the output of the file somewhere accessible later like in a .txt file, one note, or excel

3. [The FCC](https://www.fcc.gov/media/engineering/dtvmaps) has a good tool to help you figure out towers in your local area and their power output as well

## SDRconnect Mode
You will want to use SDRconnect mode if you you don't seem to be getting any hits on radar or if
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


## Expected Signals vs Actual
1. Open the reference channel 1 input and center the Hz on one of the Hz from the table you would like to test and make sure the red selected measurement point is also centered on it
2. A strongly received pilot signal will show up with +/-3MHz from the pilot Hz above the noise

<img width="1154" height="536" alt="image" src="https://github.com/user-attachments/assets/a825d9c7-615d-4f97-8984-768e9222ee6f" />

3. You may need to adjust your system in different ways to improve the reception of the pilot signal and then recheck the pilot signal, moving an antenna or cable in a small way can have surprising increases or decreases in signal quality.  Factors that may improve your signal quality are listed in the next sections.  Ideally we are looking for both a strong pilot signal that stands at least >10dB above the noise, a great SNR will be >30dB above
4. If you have tried as much as you can and it does not seem to give you a good pilot signal unfortunately you may not be able to use it, sometimes weird nulls occur even with the best signals.

## Factors Affecting Signal

<img width="972" height="543" alt="image" src="https://github.com/user-attachments/assets/0aea805f-1231-4569-9f83-eb1f75da9dac" />

Image curtesy of MIT Lincoln Labs [Video Introductory Series](https://www.youtube.com/watch?v=R70ysC8nWoI&list=PLTJdoUbywVaqtAXGpYdIpRsHBnEhpHe8K&index=2) is a great introduction for those who want to deep dive.  

I've tried to break it down into 3 sections, the signal itself, the hardware we use to receive it, and the Software settings you have available.

### Signal Propagation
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

### Hardware
#### Chosen Reference and Surveillance Antennas
Within the possible options of antennas that could pick up the frequency you are interested in there are many varieties, some better than others depending on your situation:
* [Telescopic Antenna](https://www.amazon.com/sspa/click?ie=UTF8&spc=MTo2MzEyNzM2OTIwNjA2ODY3OjE3ODQ2NTYzNDA6c3BfbXRmOjIwMDA4OTY1NDY4MDE1MTo6MDo6&url=%2FPOBADY-Sections-Telescopic-Connector-Replacement%2Fdp%2FB09BVNK7WV%2Fref%3Dsr_1_9_sspa%3Fcrid%3D1AU1COCHW5DZM%26dib%3DeyJ2IjoiMSJ9.cnxGRTSqp2_xyrZT9aey7IU1QKqW7CzaDBlru8zgRtnRWKLkvXIkFNXjjJABQN3IDFPA4S4w9QRfhEXBaMuJwepA6Zzp-P1_dIloKjPGMK9xwi6vQfsgWdN4Yen2TJyHpXlYRM17sJEq6izyXtcJ9NaEvXuCJKYLfWciEz-XSBEUNF5gi5qU4oB7_ywWozt0ry-UsV-0BqUfjOCAHrkAp-9a51KTyfq9dRjugS-tTF4.hqooXifHdkXMRRNyy7XDv0V3wmOr2nhNGmjeLXfXVHI%26dib_tag%3Dse%26keywords%3Dadjustable%2Bantenna%26qid%3D1784656340%26sprefix%3Dadjustable%2Bantenna%252Caps%252C162%26sr%3D8-9-spons%26sp_csd%3Dd2lkZ2V0TmFtZT1zcF9tdGY%26psc%3D1) very cheap, close range, very wide view, single Hz
* [TV Antenna 1](https://www.newark.com/multicomp-pro/mp011355/tv-antenna-uhf-vhf-470-862mhz/dp/67AK8810) cheap, close range, dual Hz, wide view
* [TV Antenna 2](https://www.newark.com/stellar-labs/30-2440/vhf-uhf-hdtv-60-mile-fringe-yagi/dp/88W2140) dual middle cost, middle everything, narrowest beamwidth
* [TV Antenna 3](https://www.newark.com/multicomp-pro/mp008588/tv-antenna-vhf-uhf-1-31m-length/dp/72AJ8358) dual longer distance, built in amplifier, narrow
There are also antennas that specialize in only receiving VHF or only UHF, but getting one capable of both VHF and UHF is recommended to give you more versatility when finding a tower.

#### Location and Direction of Antenna
Antenna placement strongly affects performance. Outdoor mounting is strongly preferred over indoor, since walls, roofing, and wiring attenuate and reflect signals, adding clutter and reducing sensitivity. 
Surrounding terrain and obstructions matter: houses, buildings, mountains, and dense trees can block, shadow, or reflect the signals you're trying to receive, so a clear, elevated line of sight toward your transmitter and target airspace is ideal. 
Keep each antenna at least 3–4 ft away from any neighboring antennas to minimize mutual coupling and cross-interference, which can degrade isolation between your reference and surveillance channels.
For VHF tilt the surveillance antenna upward, roughly ~30° above the horizon, so its main beam looks into the airspace where targets actually are rather than along the ground—this lifts the pattern toward aircraft and higher-altitude objects while steering its lower edge away from ground clutter, buildings, and the surface-skimming direct-path signal, improving your signal-to-clutter ratio.  It has a wide enough beamwidth usually this will cover the majority of the sky.

For UHF choose the tilt deliberately for the range/altitude row you most care about.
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
<style>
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
</style>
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
broadside of your Bistatic Geometry Baseline just not directly, away from Tx for Ref-Surv isolation

#### Antenna Polarization
it's worth rotating the surv antenna through a few slant angles to find where the DPI ridge bottoms out — the best trade might be a slant, not a clean 90°.
#### Antenna Height
#### Cabling Length and Losses
#### Cable Type RG6 vs RG11
#### Ferrite Noise
#### Outdoor Option
#### Amplifier Optional

### Configuration Settings
#### Reconfirm 
configuration settings are as intended for the tower signal you are trying to use.  Confirm Center Hz, Lat, Long, and Altitude are all correctly set.
#### Reference Gain Reduction
#### Surveillance Gain Reduction
#### Low Noise Amplifier State

<img width="861" height="870" alt="image" src="https://github.com/user-attachments/assets/e94799bc-01c6-439f-ab1c-0890e9f41a35" />




