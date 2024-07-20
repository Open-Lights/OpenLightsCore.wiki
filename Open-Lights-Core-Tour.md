# Open Lights Core
## About Open Lights Core
Open Lights Core (OLC) is the controller software that runs on an SBC with GPIO such as a Raspberry Pi. It is the bridge between light show files and the actual light show. With this software you can interact with the playlist interface to play, pause, skip, and so much more. This is a brief visual tour of OLC.

---
<img width="951" alt="image" src="https://github.com/user-attachments/assets/561ce425-c41f-42c4-8307-c221bc3d1a92">

### Playlist GUI
This is the first GUI that a user will see. On this screen there are 3 main components: the taskbar, the playlist selection menu, and the selection button. The playlist selection menu is not visible by default as there are no playlists that exist. In order to create a new playlist, create a new folder in the directory declared by the text above the "Create Playlist" button, or simply press the "Create Playlist" button to create a new playlist named "Playlist". Once a playlist is present, you must add songs. Visit the "How to Use" page under the "Uploading Songs" section to learn how to add new songs to a playlist. Once at least one song is in the playlist, select the playlist by clicking on the playlist name and then press the "Confirm" button to proceed to the Jukebox GUI.

---
<img width="951" alt="image" src="https://github.com/user-attachments/assets/ef2ba31b-459b-481c-bb42-5e4796d16ffb">

### Jukebox GUI
This is the most important and feature-filled GUI in the program. All important functions that interface with music can be done in this GUI. There are 3 main sections in this GUI: the taskbar, the song list, and the control panel. The taskbar will be covered in a later section. The song list is a clickable list of all of the songs in the selected playlist. By default the first song will be selected (highlighted), but as the jukebox proceeds through songs, the highlighted song will continue to update with the current song playing. By clicking on a song name, the jukebox will immediately jump to the selected song. There is a scrollbar on the right side of the song list to scroll for longer lists. The final section is the control panel. This houses all of the buttons, sliders, and toggles for interacting with the jukebox. At the top there is a label that informs the user about which song is currently playing in the following format: `Song Name by Artist`. Below that there is the progress bar that contains the current time out of the total time of the song. Beneath that there are 5 buttons. The leftmost one is skip button; it skips to the next song in the song list, or the first if the last song is currently playing. To the right is the rewind button; it restarts the current song from the beginning. To the right of that is the play/pause button; it starts and stops the current song. The 4th button is the shuffle button; it randomly reorganizes the songs to make the song list feel more unique. The final button is the loop button; it continues to repeat the current song until the loop button is deselected (not highlighted). At the bottom of the control panel is the volume slider. It controls how loud the sound produced is out of 100%.

---
<img width="359" alt="image" src="https://github.com/user-attachments/assets/1a4a565d-f726-414e-bd40-00bb3166abf7">

### Taskbar GUI
This is the place where all of the unique GUIs are located. These GUIs include: Playlist GUI, Song Manager GUI, Bluetooth Manager GUI, and the Debug GUI. It also houses the dark and light mode toggle. Do note that whenever something in this menu is clicked (besides the dark/light mode toggle), the current jukebox session is terminated and must be reselected in the playlist menu. The first item on the taskbar is the dark and light mode toggle. Clicking on the tabs will take the user to the corresponding GUI.

---
<img width="951" alt="image" src="https://github.com/user-attachments/assets/2af33307-a61d-4001-9783-2fa696627725">

### Song Manager GUI
This is the GUI where users can add, remove, and rename songs and playlists. It is currently a work in progress, so expect bugs. I recommend modifying the files directly at the current moment as this GUI isn't very reliable and is missing many features. Also note there is a current bug where the file explorer cannot detect playlists that were created during the session. Try restarting the application to show new playlists. On this GUI there are 3 main components: the taskbar, the playlist selector, and the song selector. The taskbar has already been covered above. The playlist selector shows all available playlists. By clicking on a playlist's name, a "delete" button will appear offering the option to delete an entire playlist and all songs within it. If you want to select the playlist to view the songs, double click on the playlist's name. After double clicking the playlist name, the song selector screen will appear. This operates exactly the same as the playlist selector screen, except it has no double click functionality and it also has a "playlists" button to return to the playlist selector screen. 

---
<img width="951" alt="image" src="https://github.com/user-attachments/assets/da30a25a-ed75-4fa2-80fb-b7ad33f47efe">

### Bluetooth Manager GUI
This is where the user can select the Bluetooth audio device and connect to it. While wired audio is *technically* supported, the user will have to configure that within the operating system's settings. Be warned that many SBCs cannot drive typical speakers, so the sound will be very low quality. This GUI has 2 main components: the taskbar and the Bluetooth selector. The taskbar has already been discussed above. At the top of the Bluetooth selector panel is the list of connectable Bluetooth devices. By default this is empty. Simply press the "refresh" button to look for new Bluetooth devices. After 5 seconds, the new devices will be added to the list. Do note that this will freeze the program for 5 seconds. If a devices has a green name, that means it is already connected to the device. If the user wants to connect to the device, click on the device's name and press the "connect" button. There is no connection success identification, so the user must rely on the Bluetooth device to tell them if it is connected. Additionally, when a device is selected, more info about the device such as its alias name and MAC Address appears above the "connect" and "refresh" buttons.

---
<img width="951" alt="image" src="https://github.com/user-attachments/assets/a829280b-618c-4650-8073-46a95b0e9cb8">

### Debug GUI
This should only be used by the user to diagnose issues with GPIO and lights. This GUI has 2 main parts: the taskbar and the debug matrix. The taskbar has already been addressed above. The debug matrix is a grid of numbered buttons that represent the GPIO pins and channels of lights. By default there are 16 channels, however if the user has less, just ignore the others as pressing them will do nothing. Pressing a usable channel button will toggle its color and also toggle the activity of a channel/GPIO pin. Green means the channel is active and the lights are on.
