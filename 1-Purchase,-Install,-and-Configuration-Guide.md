**PLEASE READ THE ORDERING ANTENNAS SECTION BEFORE PURCHASING ANTENNAS**

## General Summary
Please use this page as your initial starting point to learn about the system, how to order antennas, and how to install and configure your system for the first time.

## RETINA System Overview
<img width="897" height="552" alt="image" src="https://github.com/user-attachments/assets/d08fead2-e229-4ab4-9b7f-a803c34c31be" />

The core components of the system are the Raspberry Pi, the RSPduo, the reference and surveillance antennas, and the nearby station you select as your pilot signal. The local station emits radio waves across the surrounding area, and your antennas pick them up. The SDR digitizes both the reference waves and the reflected waves bouncing off nearby objects, and the Pi processes them into data we use to log locally and send to the cloud for post-processing and aerial signature management. For more on bistatic radar and how it works, please visit [Offworld Labs](https://offworldlabs.com/).

## Ordering Antennas
### Find Your Potential Local Towers
Before you purchase your antennas, you first need to decide which tower you will use. This determines the antenna shape you need to purchase.

#### Option A. If You Have Not Ordered or Have Not Received Our Hardware Yet

1. Go to https://towers.retina.fm/ , or if you already have your system installed, use the "Find Towers" button in the configuration flow.
1. Figure out your latitude, longitude, and altitude above sea level by allowing Tower Finder to use your location or by searching online.  The easiest way to get accurate lat and long data is to find the location of your home or node on google maps and right click, this will show very accurate coordinates that can be used.

<img width="592" height="404" alt="image" src="https://github.com/user-attachments/assets/6c806cc8-5d7a-4b68-b6a4-4e537679997a" />

1. Change the data source to the correct country, or you will not get correct results.

#### Option B. If You Have Already Received Your Hardware
1. Install your Pi and RSPduo per the Install section.
1. Configure your Pi and RSPduo per the Configuration section. Follow the normal configuration process and use the "Find Towers" configuration section to identify the list of viable towers in your area.

#### Identifying The Frequencies of Your Towers
Once you have the list of towers from tower finder or from configuration:
1. Find 2-3 towers within 20 miles of your house
1. Prioritize a VHF tower (174-216MHz) over UHF (470-608MHz) if you can as it can capture further ranges generally but UHF is still a good option
1. If neither VHF nor UHF has decent options, you can use FM as well, but make sure you choose a station with a steady stream of music — talk stations have pauses in signal when no one is speaking, and a steady stream of sound is preferred. To do this, select "Add Frequency" and add 88, 89, 90, etc., all the way to 108 to capture the full range of FM bands that may be in your area.
1. It is also recommended that you confirm those call signs still exist on [the FCC website](https://www.fccinfo.com/cmdpro.php?sz=L&wd=1920)] and that the signal is a steady, usable TV channel. High power (>15 kW) is preferred.
1. Note the each towers call signs, frequencies, longitudes, latitudes, and heights above sea level.

### Purchase Your Antennas
1. Once you have chosen your station, or have 2-3 frequency options, you are ready to purchase your antennas.
1. Choose a surveillance antenna that covers the frequencies of the towers you have chosen. A directional antenna is recommended, ideally with up to ~10 dB of gain.
1. Choose a reference antenna that also covers the frequencies of the towers you have chosen. Single-pole or dipole antennas can be used if the signal is strong enough but getting a second antenna similar to what you will use for surveillance is helpful as you want the best reference signal as well for best results.
Example antennas are shown [here](https://github.com/offworldlabs/owl-os/wiki/4-Troubleshooting-and-Tuning#chosen-reference-and-surveillance-antennas)

## Install
### Raspberry Pi & RSPduo
1. Make sure the Raspberry Pi is inside the protective case and the cooling fan and heatsink are installed properly.
1. Connect the Raspberry Pi and RSPduo with the USB A-to-B cable. It does not matter which USB slot it is plugged into.
1. Confirm the microSD card is firmly seated in the Raspberry Pi.
1. Choose a location indoors near a 120V outlet to store these devices, within range of Wi-Fi. If you have an outdoor waterproof storage case for the items, you will still need to make sure you can route a 120V plug to the case safely. Choose a location as close to the surveillance antenna as possible to reduce signal loss over the cable run.
1. You are welcome to power on the system at any time, whether or not all cables have been connected; the system is plug-and-play in any order.

If you need to reflash your microSD card to reinstall your operating system for any reason, follow [these instructions](https://github.com/offworldlabs/owl-os/wiki/OWL-OS-microSD-Card-Imaging) to flash a 64 GB or larger card.

### Antennas
1. Mount your surveillance antenna as high as possible for best signal reception. At least 10 ft off the ground is recommended, but the higher the better. If mounting on the roof, use something like a chimney for stability.
1. Your reference antenna is okay to mount indoors if it is smaller, but mounting it as high as possible is also recommended for best results.
1. Connect your coax cables and route them as directly as possible to the location of your RSPduo.
1. Connect your reference coax cable to RSPduo antenna port 1 and your surveillance antenna to antenna port 2, using the SMA-to-coax adapters. Your reference antenna may already have an SMA connector on it.
1. It is recommended you also get 2-4 ferrites for your system: install a ferrite at each end of the surveillance coax and, optionally, a ferrite at each end of the reference coax. To install a ferrite, run the coax through the ferrite core, then loop it back around once or twice through the core again for a total of 2-3 passes before connecting the coax.

## Grounding
<img width="619" height="898" alt="image" src="https://github.com/user-attachments/assets/575024fa-5bd5-4094-b7a7-ddd3f0de6a06" />

Use a grounding block in your system to ground it both to the earth (using a rod) and to your home's service-entrance earth grounding location.

1. Confirm with your local authority what is required and who is qualified to install it.
1. Often a copper #10 or #8 AWG wire is required to properly ground a system against lightning strikes.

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

## Operation
Congratulations — if you've made it this far, you are all done and your system is now capturing data! Your data will be captured and uploaded to the Offworld Labs servers and made publicly available each day for anyone to post-process. Here are some other helpful tips to monitor your system:

### Monitoring Real-Time Data
To monitor the system and the data it is picking up, go to your node dashboard at owl.local. The data being collected is explained more in depth [here](https://github.com/offworldlabs/owl-os/wiki/3-Understanding-Node-Data).

### Validating Your Data
To validate whether you are capturing aerial phenomena above you, like planes, open two screens side by side:

* Open the max-hold map from the controller screens.
* Navigate another tab to your owl.local home page and open the ADS-B map of your area.
* Confirm that when a plane flies by at a certain distance, you then see an expected track on the max-hold map at the same distance and time.

You can also let the system run for 4 hours, take a screenshot of the tracker view, and compare it to a different setup's tracker view.

### Experimenting with Other Towers & Frequencies
You can always experiment with different frequencies, and this is actually encouraged. A VHF tower 30 miles away may perform worse than an FM station 10 miles away — it all depends on your situation and setup. To compare performance, you have two options:

1. Compare the frequencies and pilot signals you are receiving using SDRconnect mode, manually checking different frequencies and gains. Follow the SDRconnect Mode walkthrough [here](https://github.com/offworldlabs/owl-os/wiki/3-Signal-Investigation).
1. Use the Validating Your Data method described above to compare performance and see how far out you can capture real data.

### Server Data
All data is made publicly available here: https://dash.retina.fm/

Navigate to the Data Explorer tab on the left and you will see all the data available for that day from every node.

We will define a wiki on the data, its format, and how to interpret it in a new page to be linked.

## Issues
If you run into issues with your system or downloading data:

* Troubleshooting steps can be found [here](https://github.com/offworldlabs/owl-os/wiki/3-Signal-Investigation)
* A list of known issues can be found [here](https://github.com/offworldlabs/owl-os/wiki/5-Known-Issues)
* Or, if you still have questions or issues, please reach out to [info@offworldlabs.com](mailto:info@offworldlabs.com)