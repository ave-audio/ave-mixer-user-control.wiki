## Low-Pass/High-Pass Filter

The Low-Pass/High-Pass Filter sub-window allows for detailed configuration of the filters applied to each output channel. This sub-window provides several options to fine-tune the filters to achieve the desired audio processing.

### Components of the Low-Pass/High-Pass Filter Sub-Window

Each output channel has dedicated controls and indicators for easy and precise adjustments:

### Filter Type
- **Description**: Select the desired filter type from the dropdown menu.
  - **Bypass**: Disables the filter, allowing the signal to pass through unaltered.
  - **Low-Pass (LP) Filter**: Allows frequencies below the cutoff frequency to pass through while attenuating frequencies above the cutoff.
  - **High-Pass (HP) Filter**: Allows frequencies above the cutoff frequency to pass through while attenuating frequencies below the cutoff.
- **Usage**: Choose the filter type based on the desired frequency attenuation.

### Frequency (Hz)
- **Description**: Set the cutoff frequency for the filter. This frequency is where the filter's response drops to -3 dB from the pass band level.
- **Usage**: Enter the desired cutoff frequency in Hz.

### Slope (dB/Oct)
- **Description**: Choose the slope of the filter, which determines how steeply the filter attenuates frequencies beyond the cutoff point.
  - Common options include:
    - 12 dB/oct (2nd order)
    - 24 dB/oct (4th order)
- **Usage**: Select the appropriate slope for the filter.

### Graphical Display
- **Description**: The graphical display shows the magnitude, phase, and group delay of the selected filter settings.
  - **Magnitude Tab**: Shows the magnitude response of the filter, indicating how much the filter attenuates different frequencies.
  - **Phase Tab**: Displays the phase response of the filter, showing how the filter affects the phase of different frequencies.
  - **Group Delay Tab**: Shows the group delay of the filter, useful for understanding the phase distortion introduced by the filter.
- **Usage**: 
  - **Red Square Anchor**: Drag the red square anchor on the frequency response curve to adjust the cutoff frequency. The cutoff frequency is referenced at -3 dB.

### Butterworth Filters

Butterworth filters are used in this blockset due to their characteristics:
- **Maximal Flatness**: The frequency response in the pass band is maximally flat, meaning there are no ripples, and the amplitude response is as smooth as possible.
- **Monotonic Response**: The magnitude response is monotonic (non-oscillatory) in both the pass band and stop band, ensuring stability and predictability.
- **Phase Response**: Although not linear, the phase response is relatively smooth, preserving the waveform shape of signals within the pass band.

### Additional Information

- Butterworth filters are ideal for audio applications due to their smooth response.
- They can be used to implement Linkwitz-Riley filters, which are common in audio crossover applications.
- More information on Butterworth filters can be found on [Wikipedia](https://en.wikipedia.org/wiki/Butterworth_filter).
- More information on Linkwitz-Riley filters can be found on [Wikipedia](https://en.wikipedia.org/wiki/Linkwitz%E2%80%93Riley_filter).

### Usage Tips

- **Adjusting Cutoff Frequency**: Drag the red square anchor on the frequency resp
