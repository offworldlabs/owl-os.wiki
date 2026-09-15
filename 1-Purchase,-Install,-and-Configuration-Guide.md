**PLEASE READ THE ORDERING ANTENNAS SECTION BEFORE PURCHASING ANTENNAS**

## General Summary
Please use this page as your initial starting point to learn about the system, how to order antennas, and how to install and configure your system for the first time.

## RETINA System Overview
<img width="897" height="552" alt="image" src="https://github.com/user-attachments/assets/d08fead2-e229-4ab4-9b7f-a803c34c31be" />

The core components of the system are the Raspberry Pi, the RSPduo, the reference and surveillance antennas, and the nearby station you select as your pilot signal. 

The local station emits radio waves across the surrounding area, and your antennas pick them up. The SDR digitizes both the reference waves and the reflected waves bouncing off nearby objects, and the Pi processes them into data we use to log locally and send to the cloud for post-processing and aerial signature management. 

For more on bistatic radar and how it works, please visit [Offworld Labs](https://offworldlabs.com/).

## Ordering Antennas
### Find Your Potential Local Towers
Before you purchase your antennas, you first need to decide which tower you will use. This determines the antenna you need to purchase.

Figure out your latitude, longitude, and altitude above sea level by allowing Tower Finder to use your location or by searching online.  The easiest way to get accurate lat and long data is to find the location of your home or node on google maps and right click, this will show very accurate coordinates that can be used.

<img width="592" height="404" alt="image" src="https://github.com/user-attachments/assets/6c806cc8-5d7a-4b68-b6a4-4e537679997a" />

#### Option A. If You Have Not Ordered or Have Not Received Our Hardware Yet
1. Go to [Tower Finder](https://towers.retina.fm/)
1. Input your address, or Lat/Long, then hit "Find Towers"

#### Option B. If You Have Already Received Your Hardware
1. Install your Pi and RSPduo per the [Install Section](https://github.com/offworldlabs/owl-os/wiki/1-Purchase,-Install,-and-Configuration-Guide#install).
1. Configure your Pi and RSPduo per the [Configuration Section](https://github.com/offworldlabs/owl-os/wiki/1-Purchase,-Install,-and-Configuration-Guide#configuration). Follow the normal configuration process and use the "Find Towers" configuration section to identify the list of viable towers in your area.

#### Identifying The Frequencies of Usable Nearby Towers
Once you have the list of towers from Tower Finder or from configuration:
1. Towers will be listed by suitability. Towers with better than -70 dBm received power will likely work (e.g. -50 dBm).  
2. Prioritize a VHF tower (174-216MHz) over UHF (470-608MHz) if you can as it can capture further ranges generally but UHF is still a good option.
3. It is also recommended that you confirm those call signs still exist on [the FCC website](https://www.fccinfo.com/cmdpro.php?sz=L&wd=1920)] and that the signal is a steady, usable TV channel. High power (>15 kW) is preferred.
4. Note the each towers call signs, frequencies, longitudes, latitudes, and heights above sea level.

Note: If neither VHF nor UHF has decent options, you can use FM as well, but make sure you choose a station with a steady stream of music — talk stations have pauses in signal when no one is speaking, and a steady stream of sound is preferred. To do this, select "Add Frequency" and add 88, 89, 90, etc., all the way to 108 to capture the full range of FM bands that may be in your area.

### Purchase Your Antennas
1. Once you have chosen your station, or have 2-3 frequency options, you are ready to purchase your antennas.
1. Choose a surveillance antenna that covers the frequencies of the towers you have chosen. A directional antenna is recommended, ideally with >10 dB of gain.
1. Choose a reference antenna that also covers the frequencies of the towers you have chosen. Single-pole or dipole antennas can be used if the signal is strong enough but getting a second antenna similar to what you will use for surveillance is helpful as you want the best reference signal as well for best results.
Example antennas are shown [here](https://github.com/offworldlabs/owl-os/wiki/4-Troubleshooting-and-Tuning#chosen-reference-and-surveillance-antennas)

## Install
### Raspberry Pi & RSPduo
1. Make sure the Raspberry Pi is inside the protective case and the cooling fan and heatsink are installed properly.
1. Connect the Raspberry Pi and RSPduo with the USB A-to-B cable. It does not matter which USB slot it is plugged into.
1. Confirm the microSD card is firmly seated in the Raspberry Pi.
1. Choose a location indoors near a 120V outlet to store these devices, within range of Wi-Fi. Choose a location as close to the surveillance and reference antennas as possible to reduce signal loss over the cable run.
1. You are welcome to power on the system at any time, whether or not all cables have been connected; the system is plug-and-play in any order.
Note: If you have an outdoor waterproof storage case for the items, you will still need to make sure you can route a 120V plug to the case safely. 

If you need to reflash your microSD card to reinstall your operating system for any reason, follow [these instructions](https://github.com/offworldlabs/owl-os/wiki/OWL-OS-microSD-Card-Imaging) to flash a 64 GB or larger card.

### Antenna Mounting
1. Mount your surveillance antenna as high as possible for best signal reception. If mounting on the roof, use something like a chimney for stability.
1. Your reference antenna is okay to mount indoors if it is smaller, but mounting it as high as possible, like on your roof, is also recommended for best results.
1. Connect your coax cables and route them as directly as possible to the location of your RSPduo.  You want to mount your antenna as close as possible to the RSPduo to keep the losses to a minimum with the signal.  
1. Connect your reference coax cable to RSPduo antenna port 1 and your surveillance antenna to antenna port 2, using the SMA-to-coax adapters. Your reference antenna may already have an SMA connector on it.
1. It is recommended you also get 2-4 ferrites for your system: install a ferrite at each end of the surveillance and reference antennas coax plugging in to the SDR, and optionally a ferrite at the antenna ends of the reference and surveillance coax. Examples are shown [here](https://github.com/offworldlabs/owl-os/wiki/4-Troubleshooting-and-Tuning#cable-length-and-losses)

### Antenna Direction
Generally point your antenna above the tree line for best results.  More on this [here](https://github.com/offworldlabs/owl-os/wiki/4-Troubleshooting-and-Tuning#cable-length-and-losses)

**Reference Antenna Direction:** Face it directly toward the location of the transmitting antenna you have chosen.  We call an imaginary line from your system to the transmitting antenna the Baseline.

**Surveillance Antenna Direction:** Imagine drawing a perpendicular line through the baseline.  You will likely have best results pointing your surveillance antenna somewhere along that perpendicular line to the baseline.  If you can locate the azimuth of the transmitting antenna that will likely tell you which side of the baseline to point your antenna toward as well.  

An example is shown here:
 
<img width="1174" height="500" alt="image" src="https://github.com/user-attachments/assets/76f0fe3c-8014-4375-88b1-a72f098dbe55" />

Your antennas would probably need to look something like this:
 
<img width="773" height="650" alt="image" src="https://github.com/user-attachments/assets/3f9786aa-e551-4a9f-8163-d2252312554d" />

## Grounding
<img width="619" height="898" alt="image" src="https://github.com/user-attachments/assets/575024fa-5bd5-4094-b7a7-ddd3f0de6a06" />

Every jurisdiction is different so make sure to look up your local codes, but generally you will likely need to:
1. Install grounding blocks near the entrance of the house for each antenna coax run
1. Install a ground rod and connect your ground block to this
1. Install a ground wire from your antenna mast to this new ground rod
1. Install a ground wire from your new ground rod to your service entrance ground rod
1. Confirm with your local authority what is required and who is qualified to install it.

Often a copper #10 or #8 AWG wire is required to properly ground a system against lightning strikes to your new ground rod.  Something like a bare 6 gauge wire may be required for your connection from one ground rod to another.

_Limitation of Liability — Grounding. Offworld Labs is not responsible or liable for any death, injury, property damage, fire, or equipment failure resulting from improper, incomplete, or non-code-compliant grounding, bonding, or earthing of this antenna system. Proper grounding in accordance with all applicable electrical codes and local authority (AHJ) requirements is the sole responsibility of the installer and/or owner._

## Configuration
### Router Connectivity
Once the Raspberry Pi is powered on and all of the components are plugged in successfully, use your phone or computer and open your Wi-Fi connections. Your node should be broadcasting its own Wi-Fi network with the SSID "node-setup," which you can connect to:

1. Connect to it and follow the steps to connect it to your router. Alternatively, if using Ethernet, it should automatically detect that it is connected to your router and come online at that point. Note: the "node-setup" network will disappear after it successfully connects to your router.
1. Go to http://owl.local/

### Software Updates
1. Accept the terms of service and the usage of cloud services.
1. Update your OS to the latest version; this can sometimes take up to an hour.
1. Download the latest RETINA package; this can also take up to an hour.

### Tower Selection
1. Input your house's latitude and longitude coordinates and its altitude in meters above sea level. Optionally use the spectrum analyzer button to get the exact dB of the tower powers near you. If the system has trouble starting up the spectrum analyzer, give it a couple of seconds; if that doesn't work, you may need to restart the configuration and try the button again.
1. Use the Find Towers button and confirm the towers you found before are still the best candidates. If there is a better tower unaccounted for in your original search, you are welcome to try that tower and frequency and see if it works for detection.
1. Choose the tower and its accompanying frequency you would like to use, and select Save & Continue.

### Gain Calibration
1. Once configuration is complete go to the configuration section and find the "Capture" section
1. Click Auto-Calibrate to have the system set up a configuration of gains that allow for best signal capture
1. Feel free to test different configurations of gains, the goal should be to have a steady -10dBFS for both reference and surveillance.  You can use Low Noise Amplifier State, Surveillance Gain Reduction, and Reference Gain Reduction to do this

<img width="849" height="802" alt="image" src="https://github.com/user-attachments/assets/c3009c2e-5fa6-4203-ad2b-f6182eaf5dad" />

## Operation
Congratulations, if you've made it this far, you are all done and your system is now capturing data! Your data will be captured and uploaded to the Offworld Labs servers and made publicly available each day for anyone to post-process. Here are some other helpful tips to monitor your system:

### Monitoring Real-Time Data
To monitor the system and the data it is picking up, go to your node dashboard at owl.local. The data being collected is explained more in depth in the [Understanding Node Data Page](https://github.com/offworldlabs/owl-os/wiki/3-Understanding-Node-Data).

### Validating Data Collection
To validate whether you are capturing aerial phenomena above you, like planes, open two screens side by side:
* Open the max-hold map from the controller screens.
* Navigate another tab to your owl.local home page and open the ADS-B map of your area.
* Confirm that when a plane flies by at a certain distance, you then see an expected track on the max-hold map at the same distance and time.

You can also let the system run for 4 hours, check back in, and hopefully it will display tracks of detected objects similar to this:

<img width="1200" height="300" alt="image" src="https://github.com/user-attachments/assets/6ca28c36-a0fe-4934-a66e-f58b22098c6a" />

### How to Interpret the Data
Great, I'm collecting data, but what is this data?  [The Understanding Node Data Section](https://github.com/offworldlabs/owl-os/wiki/3-Understanding-Node-Data) is a deeper dive into the data being collected, how to interpret it, and what targets will look like.

### Experimenting with Other Towers & Frequencies
You can always experiment with different frequencies, and this is actually encouraged. A VHF tower 30 miles away may perform worse than an UHF station 10 miles away, it all depends on your situation and setup. To compare performance, you have two options:

1. Compare the frequencies and pilot signals you are receiving using SDRconnect mode, manually checking different frequencies and gains. Follow the SDRconnect Mode walkthrough [here](https://github.com/offworldlabs/owl-os/wiki/4-Troubleshooting-and-Tuning).
1. Use the Validating Your Data method described above to compare performance and see how far out you can capture real data.

### Server Data
All data is made publicly available on [our RETINA server](https://dash.retina.fm/)

Navigate to the Data Explorer tab on the left and you will see all the data available for that day from every node.

Work is actively ongoing to improve server side data aggregation and features so please give us some time to make improvements here!

## Issues
If you run into issues with your system or downloading data:

* Troubleshooting signal strength issues can be found [here](https://github.com/offworldlabs/owl-os/wiki/3-Signal-Investigation)
* A list of known issues can be found [here](https://github.com/offworldlabs/owl-os/wiki/5-Known-Issues)
* Or if you still have questions or issues, please reach out to [info@offworldlabs.com](mailto:info@offworldlabs.com)