# Materials List for Open Lights Core
### Hardware
- An aarch64/arm64 SBC with GPIO and at least 1GB of RAM
- A 5V relay board
  - A Solid State Relay is recommended for longevity
- GPIO jumper cables (1 per relay channel, 1-2 grounds per relay, 1 5V)
- SD Card (for SBC OS)
- USB Drive
  - 32GB and above is recommended as WAV files are large, however you can scale this to whatever suites your playlists best
- Outlets (1 per channel)
- General purpose wire
  - I would suggest black and white wires to distinguish between positive and neutral
- Screwdriver
- Wire cutters/strippers
- Small display
  - I recommend finding a ~7 inch **touchscreen** display for optimal use
- HDMI/Mini HDMI cable
  - Typically the screen comes with this cable
- SBC Power Cable
  - For a Raspberry Pi, it is a USB C cable
- Screen -> SBC cable
  - This is for screen power and touchscreen capabilities. It is Micro USB on my model, so make sure the cable **supports data transfer**
- A Plug
- Power Switch (Recommended)
### Software
- A 64-bit compatible Operating System such as [Diet Pi](https://dietpi.com/)
- [Rust](https://www.rust-lang.org/tools/install)
---
# Materials List for Open Lights Editor
### Hardware
- PC, Mac, or laptop
- Dedicated Nvidia GPU (Optional)
  - This is for running the music separation AI
- At least 4GB of spare RAM
### Software
- Windows, Linux, or MacOS
  - Demucs AI only supports Nvidia on Windows
- [Java 21](https://adoptium.net/) or later