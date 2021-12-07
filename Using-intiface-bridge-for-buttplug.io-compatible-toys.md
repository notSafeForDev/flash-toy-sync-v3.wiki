intiface-bridge is an application included in the latest release of flash-toy-sync, that makes it compatible with [buttplug.io](https://buttplug.io/), for supporting a wide variety of toys. Right now intiface-bridge only supports toys using single linear actuators, such as Kiiroo Keon. You can see a full list of buttplug.io supported toys [here](https://iostindex.com/?filter0Availability=Available,DIY&filter1Connection=Digital). It also only supports Windows for the time being.


Note: When running intiface-bridge, you're likely to get a Windows Security Alert. This is due to intiface-bridge being built as a node app, which is able to make network requests. So it simply acts as a security measurement, and is not something that indicates that the program is malicious. If you're unsure about it, feel free to look at the source code for intiface-bridge, which is available in this repository.

---

To use it:

1. Download and install Intiface Desktop: https://intiface.com/desktop/

2. If your toy features a bluetooth mode, put it into that. If not, consult the user manual for your toy, on how to connect it to a device

3. Depending on the toy, you might need to connect the toy to your PC in the bluetooth settings

4. In Intiface Desktop, open the Devices tab and click the button: 'Start server and scan for devices'

5. After your toy shows up in the panel, click: 'disconnect from server', this is important as only one client can be connected to the intiface server. If done correctly, you should see that your device is connected in the Server Status tab

6. Run intiface-bridge.exe, which is provided in the latest release of flash-toy-sync

7. If you get the Windows Security Alert, click: Allow access

8. In flash-toy-sync, change Toy Connection Type to: Intiface Desktop


If everything was done correctly, you should see: "Connected to intiface server" in intiface-bridge.