## Summary
Use this section to learn to open up SDRconnect, review the signals you are best receiving, configure your system to that signal, understand factors that may affect signal.  Use this information to just purely check the different signals you could use as options in your area or to help root cause why you may not be picking up targets.

## Find Theoretical Best Signals
1. Go to https://towers.retina.fm/, Use My Location, and make sure the correct Data Source is selected

<img width="1319" height="833" alt="image" src="https://github.com/user-attachments/assets/5dc06d81-d756-4c4d-8558-cbff48b937ae" />

2. Take note of which systems are rated as Ideal (if none, then use Good).  Prioritize VHF and then UHF.  Save the Callsign, Lat, Long, Altitude, Hz, and expected Rx Power.  It's recommended you save the output of the file somewhere accessible later like in a .txt file, one note, or excel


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
* Tower Location and Power, don't choose a tower too close, but also there is some wiggle room and may be worth testing
* Tower Antenna Direction
* VHF vs UHF vs FM reflectivity off atmosphere and trees
* VHF vs UHF vs FM off of target objects
* FM consistent signal issue FM range resolution collapses during quiet/spoken passages because instantaneous bandwidth drops and cochannel (multiple signals closer in Hz)

### Hardware
* Chosen Reference and Surveillance Antennas
* Location of Antenna, indoor/outdoor, mountains/buildings/trees, relative to transmitter and targets, minimum 3-4ft away from neighboring any antennas
* Direction of Your Antennas, line of sight with trees/buildings, vertical orientation, broadside of your Bistatic Geometry Baseline just not directly, away from Tx for Ref-Surv isolation
* Antenna Polarization. it's worth rotating the surv antenna through a few slant angles to find where the DPI ridge bottoms out — the best trade might be a slant, not a clean 90°.
* Antenna Height
* Cabling Length and Losses
* Cable Type RG6 vs RG11
* Ferrite Noise
* Outdoor Option
* Amplifier Optional

### Configuration Settings
* Confirm your configuration settings are as intended for the tower signal you are trying to use.  Confirm Center Hz, Lat, Long, and Altitude are all correctly set.
* Reference Gain Reduction
* Surveillance Gain Reduction
* Low Noise Amplifier State

<img width="861" height="870" alt="image" src="https://github.com/user-attachments/assets/e94799bc-01c6-439f-ab1c-0890e9f41a35" />




