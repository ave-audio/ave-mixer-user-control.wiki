# Graphic Equalizer (31 Bands)

The Graphic Equalizer blockset provides detailed control over the frequency response of the audio output. This panel consists of 31 bands, each representing a 1/3 octave width, allowing for precise adjustments to the audio signal. This is particularly useful in live sound, recording, and broadcast applications where specific frequency adjustments are necessary to achieve optimal sound quality.

## Components of the Graphic Equalizer Panel

Each output channel's equalizer panel consists of the following components:

### Magnitude Display
- **Description**: A graphical representation of the equalizer's effect on the audio signal's magnitude across different frequencies. [Learn more about Magnitude](https://en.wikipedia.org/wiki/Magnitude_(mathematics))
- **Usage**: Visualize the adjustments made to each frequency band.

### Phase Tab
- **Description**: Displays the phase response of the audio signal as affected by the equalizer settings. [Learn more about Phase](https://en.wikipedia.org/wiki/Phase_(waves))
- **Usage**: View and analyze the phase shifts introduced by the equalizer.

### Group Delay Tab
- **Description**: Displays the group delay of the audio signal as affected by the equalizer settings. [Learn more about Group Delay](https://en.wikipedia.org/wiki/Group_delay_and_phase_delay)
- **Usage**: View and analyze the time delays introduced by the equalizer at different frequencies.

### Band Sliders
- **Description**: 31 vertical sliders, each corresponding to a specific frequency band. [Learn more about 31-band Equalizers](https://en.wikipedia.org/wiki/Equalization_(audio)#Graphic_equalizer)
- **Usage**: Adjust each slider to boost or cut the gain for its respective frequency band. The gain can be adjusted between -12 dB and +12 dB in 0.5 dB steps.

### Draggable Anchors
- **Description**: Red square anchors on the magnitude display.
- **Usage**: Drag these anchors to adjust the gain for each frequency band visually.

### Frequency Bands
- **Description**: Each slider is labeled with its center frequency, ranging from 20 Hz to 20 kHz.
- **Usage**: Use the sliders to modify the audio signal's response at specific frequencies.

### Equalizer Controls
- **EQ Bypass**
  - **Description**: A button to bypass the equalizer, allowing the signal to pass through unaffected.
  - **Usage**: Click this button to compare the equalized signal with the original signal.
- **EQ Flat**
  - **Description**: A button to reset all sliders to 0 dB, flattening the equalizer curve.
  - **Usage**: Click this button to reset the equalizer settings to a neutral position.

### Equalizer Copy
- **Description**: A button to open the equalizer copy settings.
- **Usage**: Click this button to copy the current equalizer settings to another channel or save them for future use.
