# Open Lights BeatMaker
## About Open Lights BeatMaker
Open Lights BeatMaker (OLB) is the editing software that creates light shows for Open Lights Core. The json files outputted by this machine can then be transferred to the external, removable storage of your SBC (Raspberry Pi and similar) and placed in the playlist of your choice. 

---

![image](https://github.com/user-attachments/assets/3a9b4421-e047-4cbd-8cb5-c92c4a276b1c)
### Installation GUI
This is the first GUI that will only pop up once unless the config is edited. It allows you to install the Demucs AI which allows for more accurate and intricate beat generation. This is only available on Windows 10/11. After selecting the Demucs AI installation button, a loading bar will appear that will give the current status of the installation. The user must be connected to internet while doing this process.

---

![image](https://github.com/user-attachments/assets/a6f7295c-f021-4487-b6df-b62336a3d764)
### Main GUI
This is the main workspace for creating light shows. It contains multiple components: the taskbar, the Beat Data panel, and the Light Demo panel. Each of these will be broken down.

---
![image](https://github.com/user-attachments/assets/5af4efe0-fcc4-492c-8178-e51fa8716e41)
### The Taskbar
This contains all of the main functions of the program, neatly packed into a single row at the top of the screen. There are nine main components which will be explained in further detail below:
- File: Contains all File/Saving related tasks
  - Open WAV: Opens the File Explorer to select an audio file (.wav format)
  - Open Beat: Opens the File Explorer to select a beat file (.json format)
  - Save All: Saves all current Beat Guides to a json file located at `openlights/saves/song_name.json`
- Edit: Contains all functions for editing a light show
  - Add Beat Guide: Adds a new Beat Guide to the workspace
  - Remove Beat Guide: Removes the specified Beat Guide
  - Merge Beat Guides: Merges two beat guides into one
  - Channel Settings: Opens the Channel Configuration screen
- Generate: Contains all functions for automatic beat generation
  - Generate Percussion Beat Files: Generates beats based on percussion sounds (drums, bells, etc)
  - Generate Complex Beat Files: Mixes multiple generation techniques
  - Generate Beat Extractor Beat Files: Extracts the beats per minute (BPM) of the audio
  - Generate Onset Extractor Beat Files: Extracts onset/rhythm detections
  - Generator Configuration: Opens the Generation Configuration screen
- Effects: Opens the Effects screen to create more advanced lighting effects
- AI Generation`*`: Beat Generation using the Demucs AI
  - Generate with 4 Stems: Generates 5 Beat Guides for Vocals, Bass, Drums, Other, and BPM
  - Generate with 6 Stems: Generates 7 Beat Guides for Vocals, Bass, Drums, Piano, Guitar, Other, and BPM
- Record: Opens the Beat Recorder screen to create custom light shows
- Play/Pause: Starts/stops the current audio and light show demo
- Rewind: Restarts the current audio at time 0:00
- Song Position: Shows the current song position and allows editing to go to a custom position (**WIP**)

`* AI Generation is only available if Demucs is installed` 

---

![image](https://github.com/user-attachments/assets/110dee42-4296-42d7-a125-06e3ccc630de)
### Beat Data Panel
This panel shows all current Beat Guides. A Beat Guide houses all beat intervals that are editable by clicking and typing inside of the text box. If an ending point is `0.000` then that beat is considered a blink. Pressing the `+` will add a new beat interval after the row. Pressing the `x` will delete that row. Pressing the `Edit Channel Info` button will allow the user to select which channels should be represented by this Beat Guide. The selected channels or title will appear below the `Edit Channel Info` button if applicable. If a Beat Guide becomes too large in either the y direction, a scroll bar will appear. If too many Beat Guides are in the Beat Data Panel, a horizontal scroll bar will also appear.

---
![image](https://github.com/user-attachments/assets/626df538-8a77-4bf4-8720-a4c9f718c7d0)
### Light Demo Panel
This will roughly demonstrate what the current light show would appear as if exported. The grid of "channels", labelled with the corresponding channel, will automatically adjust if the window dimensions are changed to maximize room. A vertical scroll bar will appear if necessary. If a "channel" is green, that means it is active (lit). The user can click on the "channel" box to toggle. If Demucs AI is installed, multiple buttons will appear below the grid of "channels". These represent the different instrumentation. Toggling these by clicking will disable the corresponding Beat Guide to toggle the visibility of the lights for that instrument (**WIP**).

---
![image](https://github.com/user-attachments/assets/bb8169bc-82fa-4d47-a9ba-93c4428de003)
### File Explorer
The file explorer allows the user to select files to upload into Open Lights BeatMaker. The `Back` button allows the file explorer to go up a directory (go to the parent directory). The current directory is also displayed on the screen at the top. Under `Files` is a list of all files and folders in that directory. Folders will be marked with `(Folder)` at the end. To enter a folder, click on it. When the file you want is selected by clicking on it, press `Open`, or press `Cancel` to stop the file uploading operation.

---
![image](https://github.com/user-attachments/assets/cb32665b-10b8-4082-9ed9-7e50d0ed634c)
### Channel Configuration
The channel configuration screen contains the option to set the total amount of channels present. Match this up with the channels present on the device being used to run Open Lights Core. 16 is the default. Press `Save` to save any changes and exit the screen.

---
![image](https://github.com/user-attachments/assets/f960b17b-2fea-4de4-ad22-3c08a3e99aca)
### Generation Configuration
This menu contains all configurable variables for the generators in this software. Each will be described below:
- Percussion Sensitivity: How defined a beat must be to be considered a percussive beat
- Percussion Threshold: How loud a beat must be to be considered a percussive beat
- Complex Peak Threshold: How loud a beat must be to be considered a beat
- Complex Minimum Inter Onset Interval: (**WIP**)
- Complex Silence Threshold: How quiet a beat must be to be ignored
The `Defaults` will reset all of the above values to their defaults. The `Save` button will save these values to a config file to be stored (**WIP**)

---
![image](https://github.com/user-attachments/assets/3e82fb03-f28e-4313-a9cf-d2669c29c336)
### Effects Selection
**This menu is a work in progress!** It contains some preconfigured effects such as Build Up and Chase. It has a light show demo panel similar to the one on the main GUI. The drop down menu allows the user to select which effect they would like to import. The `Select Channels` button allows the user to press the demo panel to select which channels should be included in the effect. Below that button are some configurable options that will vary depending on the effect selected. The `Save Changes` button will apply all changes to these variables and begin the demo. `Export` will fit the effect into the Beat Guides (**WIP**). `Close` will exit the effects menu and cancels all changes.

---
![image](https://github.com/user-attachments/assets/0078409f-a4f4-4b28-8658-b642415eefcf)
### Beat Recorder
This recorder allows the user to create their own custom light show. By pressing the button, a "blink" will be created. By holding the button, a "held beat" will be created for the duration the button is held. After the song is finished, the recorded data will be added to a new Beat Guide where the channel can then be selected. A WAV file must be selected in `File -> Open WAV` first. `Close` stops the recorder and creates a Beat Guide with the information it had before termination.
