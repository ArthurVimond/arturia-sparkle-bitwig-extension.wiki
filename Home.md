# Arturia SparkLE Bitwig extension Documentation

![Arturia SparkLE](https://github.com/user-attachments/assets/bd4370af-c41a-4d45-b0a9-3d58c07124f2)

## Installation

1. Download the latest release [here](https://bitwig.arthurvimond.fr/extensions/arturia/sparkle/Arturia-SparkLE-0.2.0.zip)
2. Extract the ZIP file. It contains a file named **Arturia-SparkLE.bwextension**
3. Copy that file in the following location depending on your OS:
 * Windows: `%USERPROFILE%\Documents\Bitwig Studio\Extensions`
 * Mac: `~/Documents/Bitwig Studio/Extensions`
 * Linux: `~/Bitwig Studio/Extensions`

NB: Since Bitwig Studio 4.3 you can simply drag and drop the file on it's main window and the file will be automatically copied in the correct folder!

4. Start Bitwig Studio and open the Dashboard. Select Settings and Controllers.
5. Click on **Add controller**, select **Arturia**, then **SparkLE** and click on **Add**.

## Feedback and Bug Reports
Fill free to check the [Issues](https://github.com/ArthurVimond/arturia-sparkle-bitwig-extension/issues) and open a new one to report bugs or if you have suggestions to improve it.

## Manual

### Overview

This SparkLE extension has been thought as a direct integration of the Bitwig's Drum Machine device, and is not using the Spark software at all. It's main purpose is to provide a complete integration both at the production stage and for live set performances. As an example, you can work with a single Drum Machine device at the root off a track but also group as many Drum Machine devices as you want in an Instrument Selector device, and select which one you want to use directly from the SparkLE MIDI controller (more on that later).

NB: This extension works in **Spark Mode** (not MIDI mode) which is the default mode when the device is turned on. Ensure that the Spark Mode led on the top right is turned on.

### Drum pads

Like on the original Spark software, the 8 drum pads are used to trigger drum sounds. It's divided into 2 banks where the 1-8 / 9-16 button (on the right of the Select button) is used to switch to the second bank, to have 16 playable drum pads in total.

To select a specific drum pad, first keep the Select button pressed before pressing a drum pad. You will notice the small led below the pad turning on when the corresponding pad is selected.

### Mute & Solo

Pressing the Mute button will switch the the mute mode where each pressed drum pad will be muted independently from each other. As the opposite of the original Spark software, leaving the Mute mode by pressing the Mute button again will not clear the muted pads. They will be muted as long as you unmute them by pressing the corresponding pad again. If you want to clear the muted pads all at once, first press the Select button before pressing the Mute button.

This works the same for the Solo mode.

If you would prefer to keep the original behavior (same as the Spark software), fill free to request it in the Issue section, so I can later add an option to select between those two behaviors in the extension Settings.

### Browser

The browser section is composed of the big rotative and push encoder as well as the Project, Kit and Instrument buttons below. Each one has a different purpose, based on your setup.

#### Project Selection

Pressing this button will only have effect if the root instrument on the track is an Instrument Selector. In fact, in the context of a live set, you will probably need to switch between multiple drum kits (corresponding to a different songs). This button allows you to enter in the Instrument Selector active chain selection. While in this mode, you will notice the **Proj.** button keeps lighting in blue. Move the big browser knob to select the drum kit you want among the Instrument Selector list. Pressing the **Proj.** button again will leave the chain selection mode.

#### Kit Selection

Pressing this button will both work if the root instrument on the track is a Drum Machine or if you embedded the nested Drum Machine in an Instrument Selector device. It will open the popup browser to change the currently selected drum kit. Browse the kit you want by moving the big browser knob then load it by pushing the big browser knob. Pressing the **Kit** button while the popup browser is open will close it without changing the drum kit.

#### Instrument Selection

Pressing this button will both work if the root instrument on the track is a Drum Machine or if you embedded the nested Drum Machine in an Instrument Selector device. It will open the popup browser to change the currently select drum pad. Browse the sound you want by moving the big browser knob then load it by pushing the big browser knob.
If there was no instrument loaded on the drum pad, a new Sampler device will be inserted, with some default parameter values applied to it, like the Sustain down to the minimum, useful for the Decay to have an effect when tweaked by the corresponding instrument parameter knob (see the **Instrument Parameters** section below). You will also notice that a Filter device is inserted as well (if not already present), which is used by the Filter bank of the Instrument Parameters knobs.
Pressing the **Instrument** button while the popup browser is open will close it without changing the instrument on the drum pad.

### Clip selection

#### Pattern

When you are in the Pattern mode on the SparkLE controller, the MIDI clips in Bitwig are bounds to the 16 steps pads. Pressing a step pad will launch the corresponding MIDI clip in Bitwig. If no clip is present at the pressed step pad, it will first create a new empty clip with a default length of 1 bar. If you just want to select a MIDI clip without launching it, first press the **Select** button before pressing the corresponding step pad. By keeping the **Select** button pressed, the selected clip is highlighted in blue. When you release the Select button, that's the playing clip which is highlighted in blue.

#### Bank

If your Bitwig project contains more than 16 MIDI clips on the Drum machine track (especially for a live set project), the **Bank** button is used to select another clip bank. Finally, the combination of both the **Bank** and **Pattern** buttons offers you 16 x 16 possible MIDI clips selection.

### Sequencer

Pressing the **Seq.** button will switch to the Sequencer mode. The Sequencer mode shows the active steps of the currently selected drum pad, for the current playing MIDI clip. Pressing one of the 16th steps pads will enable of disable the corresponding 1/16 step on the MIDI clip in Bitwig.

To change the clip length, keep pressing the Select button and press the left or right arrow buttons of the **Pattern Length** section. The corresponding leds above will turn on accordingly. When the **Select** button is not pressed, pressing those left and right arrow buttons will move the current clip sequencer selection, allowing you to toggle the next steps pads. In total, you can edit a MIDI clip with a length of 64 steps (4 bars).

When you select another drum pad (by pressing Select and the corresponding drum pad), the steps leds will update accordingly to show you which step is currently active for this selected drum pad.

### Tune

Pressing the **Tune** button will switch to the Tune mode. In this mode, the steps pads are used to apply a transposition by semitone for the currently selected drum pad. It's directly bound to the Sampler device's Speed parameter, where the step 9 corresponds to the speed 100%. Pressing the steps on the left will apply a lower speed, pressing the steps on the right will apply a higher speed, calculated to act as semitone transposition. For now, the steps are not lighting up to reflect the currently applied transposition, but if you think it's really important to you, fill free to open a new issue.

### Instrument Parameters

Instead of limiting the instrument parameters to only 3 (like in the original Spark software), this extension allows you to switch between 3 banks of 3 parameters each, using the buttons on the right of the X/Y Pad, in the **Instrument** column: **Filter**, **Send 1/2** and **Pan Level**. Each parameter is applied on the currently selected pad, so they act independently for all the 16 possible Drum Machine pads.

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

### Transport

On the top left of the SparkLE controller, the **Rec** button will enable the Overdub in the launcher clip. The **Stop** button will stop the global project playing. The **Play/Pause** button will also play and pause the global project playing.

The **Tempo** knob will change the global project tempo.
Keeping pressing the Select button before turning the **Tempo** knob will change the Groove's shuffle amount.

The **Volume** knob will change the currently selected track's volume.

As a reminder, you can pin the selected track to "lock" the SparkLE controller on a specific track, even if you selected another track. This is done by clicking the pin button in the SparkLE extension settings popup on the top right in Bitwig.

You can toggle the **Metronome** on and off by pressing the step pad 14 while the **Select** button is pressed.
You can toggle the **Velocity** on and off by pressing the step pad 16 while the **Select** button is pressed. When the velocity is turned off, pressing the Drum pads will always have a fixed velocity of 100. It will not change the notes velocity inside the MIDI clip.

### Missing / Unused controls

The following controls are not implemented yet:
* X/Y Pad
* Global **Filter**, **Slicer** and **Roller** buttons
* **Copy** and **Erase** buttons
* Loop section (**On** button, **Divide** and **Move** knobs)
* **Quantize On/Off** (on the top left when **Select** is pressed)
* **Save**, **Redo** and **Undo** (on the steps pad 9, 10 and 11)

Some of these controls implementations are planned for future versions, some other controls usage are not defined yet.
Fill free to open a new issue to give your suggestions.

Overall feedback is really appreciated.

Thank you for your time.
Have fun!