**Required Devices:**
- **Interactive Technologies Device:** CueServer 2 or CueServer 3 (Uncertain if the script functions correctly with CueServer v1)
- **Shelly Device:** Gen2+ devices that support scripting and have input instances. Some examples are the Shelly Plus i4 (which has four inputs), Shelly Plus 1 (Mini), Shelly Plus 1 PM (Mini), Shelly Plus 2 PM, Shelly Plus Uni, Shelly Pro 1, Shelly Pro 1 PM, Shelly Pro 2, Shelly Pro 2 PM, Shelly Pro 3, Shelly Pro 4 PM and Shelly Pro Dual Cover PM. However the number of inputs depends on the model
- **Pushbuttons/Switches:** Wired switches that connect to the Shelly device for triggering cues

---

**Hardware Setup:**
- Connect the pushbutton or switch to your Shelly device. Follow the wiring instructions in the Shelly documentation
-  Make sure all devices are on the same local network or accessible remotely if needed


---

1. **Download and edit configuration:**
   - Download the [cuetrigger-for-shelly-it.js](https://raw.githubusercontent.com/gobo-ws/cuetrigger-for-shelly/refs/heads/main/scripts/interactive%20technologies/cuetrigger-for-shelly-it.js) file
   - Open the file with a text editor to edit the configuration section

2. **Configuration section:**
   - **hostname:** Enter the hostname or IP address of the CueServer device (e.g., `192.168.33.2`)
   - **mode:** Choose your preferred mode. Options are: `'switch'`, `'pushbutton'` Switch mode will send the command `Cue Start`/`Cue Stop`, pushbutton mode will send the command `Cue Start`

3. **Cue IDs:**
   - Enter the Cue IDs for each switch/pushbutton.
   - Example:
     - `cueId1`: Cue ID for switch/pushbutton 1
     - `cueId2`: Cue ID for switch/pushbutton 2
     - `cueId3`: Cue ID for switch/pushbutton 3
     - `cueId4`: Cue ID for switch/pushbutton 4

       <img src="https://raw.githubusercontent.com/gobo-ws/cuetrigger-for-shelly/refs/heads/main/gfx/config_section_it.png" alt="Configuration Section" width="600" />

6. **Default script example:**
     - The values set in the configuration section will be the default values. However thanks to KVS (Key-Value Storage), you can update them remotely later without modifying the script directly in the Shelly web interface

7. **Add the script to your Shelly device:**
   - Open your web browser and enter the hostname/IP of your Shelly device
   - Click on the "Scripts" menu option
   - Click the "Create script" button
     
     <img src="https://raw.githubusercontent.com/gobo-ws/cuetrigger-for-shelly/refs/heads/main/gfx/add_script.png" alt="Add script" width="600" />
     
   - In the "Script name" field, name the script (for example, CueTrigger for Shelly)
   - Paste the code into the white field and click "Save"
   - Press "Start". In the "Console" box you should now see the text: "CueTrigger for Shelly is running in switch mode. CueServer:"
  
      <img src="https://raw.githubusercontent.com/gobo-ws/cuetrigger-for-shelly/refs/heads/main/gfx/script_running.png" alt="Script is running" width="600" />

8. **Example command to update configuration using KVS:**
   - To connect to the Shelly device at `192.168.33.1` and update the Cue with ID 2 to `32`, open your web browser and enter the following URL:
     ```
     http://192.168.33.1/rpc/KVS.Set?key="cs_cueId2"&value="32"
     ```
9. **Restart the script after updating a KVS variable:**
   - Stop script 1:
     ```
     http://192.168.33.1/rpc/Script.Stop?id=1
     ```
   - Start script 1:
     ```
     http://192.168.33.1/rpc/Script.Start?id=1
     ```