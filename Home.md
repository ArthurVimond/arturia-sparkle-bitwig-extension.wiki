# Arturia SparkLE Bitwig extension Documentation

![Arturia SparkLE](https://github.com/user-attachments/assets/bd4370af-c41a-4d45-b0a9-3d58c07124f2)

## Installation

TODO
1. Download the latest release [here](https://bitwig.arthurvimond.fr/extensions/arturia/sparkle/Arturia-SparkLE-0.1.zip)
2. Extract the ZIP file. It contains a file named Arturia-SparkLE.bwextension
3. Copy that file in the following location depending on your OS:

* Windows: %USERPROFILE%\Documents\Bitwig Studio\Extensions\
* Mac: ~/Documents/Bitwig Studio/Extensions/
* Linux: ~/Bitwig Studio/Extensions/ Since Bitwig Studio 4.3 you can simply drag and drop the file on it's main window and the file will be automatically copied in the correct folder!

4. Start Bitwig Studio and open the Dashboard. Select Settings and Controllers.
5. Click on **Add controller**, select **Arturia**, then the **SparkLE** and click on **Add**.

## Feedback and Bug Reports
Fill free to check the [Issues](https://github.com/ArthurVimond/arturia-sparkle-bitwig-extension/issues) and open a new one to report bugs or if you have suggestions to improve it.

## Manual

### Overview

This SparkLE extension has been thought as a direct integration of the Bitwig's Drum Machine device. It's main purpose is to provide a complete integration both at the production level and for live sets. In that sense, you can group as many Drum Machine devices as you want in an Intrument Selector device, and select which one you want to use directly from the SparkLE MIDI controller. More on that layer.

### Drum pads

TODO

### Browser

#### Project Selection

TODO

#### Kit Selection

TODO

#### Instrument Selection

TODO

### Clip selection

#### Bank

TODO

#### Pattern

TODO

### Sequencer

TODO

### Tune

TODO

### Mute & Solo

TODO

### Instrument parameters

Instead of limiting the instrument parameters to the 3 like in the original Spark VST, this extension allows you to select between 3 banks of 3 parameters each, using the buttons from the X/Y Pads: Filter, Send 1/2 and Pan Level.

- Filter:
  * Param 1: selects the Filter device's type, either a low-pass filter when turned in anti-clockwise, or a high-pass filter when turned clockwise. Every time you turn the knob with also reset the cutoff frequency and the resonance to their default value.
  * Param 2: controls the Filter device's resonance
  * Param 3: controls the Filter device's cutoff frequency

- Send 1/2:
  * Param 1: controls the Send 1 amount
  * Param 2: controls the Send 2 amount
  * Param 3: controls the Send 3 amount

- Pan Level:
  * Param 1: controls the panorama
  * Param 2: controls the volume
  * Param 3: controls the decay. Even if the default inserted device is the Sampler for newly created Drum machines kits, this parameter will also change the decay for the following devices (for existing kits): E-Kick, E-Snare, E-Clap, E-Hat.