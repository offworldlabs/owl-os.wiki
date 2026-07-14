## Summary
Use this section to learn to open up SDRconnect, review the signals you are best receiving, configure your system to that signal, understand factors that may affect signal.  Use this information to just purely check the different signals you could use as options in your area or to help root cause why you may not be picking up targets.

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


