## Summary
Use this section to learn to open up SDRconnect, review the signals you are best receiving, configure your system to that signal, understand factors that may affect signal.  Use this information to just purely check the different signals you could use as options in your area or to help root cause why you may not be picking up targets.

## SDRconnect Mode
1. Make sure configuration is complete go to your home dashboard, open up the config tab, click Mode: SDRconnect, and hit Apply Changes
1. Figure out the IP address of your Pi by:
   * logging into your router or ISP app and looking up the device IPs currently connected
   * In windows open up command prompt and enter the command: ping owl.local -4, the IP address will then crop up
   * we will add the IP address to the network section of owl.local in the not too distant future
1. Download the SDR Connect software https://www.sdrplay.com/sdrconnect/
1. In SDRconnect navigate to the "..." button near the wrench at the top, add and name your Remote device anything, add the IP address found, add port 50000, and leave everything else.  Make sure to test the connection to make sure it is on the network and detecting it properly.
1.  At the top left of the screen hit the circular arrow to refresh and then it should autodetect the connected system
1.  Hit the green arrow to run
1.  Click the 2 gears icon at the top left and make sure the sampling is set to it's 10MHz widest and that the gain is set mid way for now
You are now good to experiment with your antenna and wiring to try to find the best pilot signal to utilize for your node

## Compare Expected Signals vs Actual

## Reconfigure your system

## Factors Affecting Signal

### Received Signal

#### In Your Control

#### Out of Your Control

### Hardware

#### In Your Control

#### Out of Your Control

### Signal Processing

#### In Your Control

#### Out of Your Control


