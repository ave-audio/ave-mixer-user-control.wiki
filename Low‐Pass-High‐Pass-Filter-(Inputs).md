## Low-Pass/High-Pass Filter Sub-Window

The Low-Pass/High-Pass Filter sub-window allows for detailed configuration of the filters applied to each input channel. This sub-window provides several options to fine-tune the filters to achieve the desired audio processing.

### Filter Type

The available filter types include:

- **Bypass:** Disables the filter, allowing the signal to pass through unaltered.
- **Low-Pass (LP) Filter:** Allows frequencies below the cutoff frequency to pass through while attenuating frequencies above the cutoff.
- **High-Pass (HP) Filter:** Allows frequencies above the cutoff frequency to pass through while attenuating frequencies below the cutoff.

### Controls

1. **Filter Type:**
   - Select the desired filter type from the dropdown menu (Bypass, Low-Pass, or High-Pass).

2. **Frequency (Hz):**
   - Set the cutoff frequency for the filter. This frequency is where the filter's response drops to -3 dB from the pass band level.

3. **Slope (dB/Oct):**
   - Choose the slope of the filter, which determines how steeply the filter attenuates frequencies beyond the cutoff point. Common options include:
     - 12 dB/oct (2nd order)
     - 24 dB/oct (4th order)

4. **Graphical Display:**
   - The graphical display shows the magnitude, phase, and group delay of the selected filter settings.
   - **Red Square Anchor:** You can drag the red square anchor on the frequency response curve to easily adjust the cutoff frequency. The cutoff frequency is referenced at -3 dB.

### Graphical Display Tabs

1. **Magnitude Tab:**
   - Shows the magnitude response of the filter, indicating how much the filter attenuates different frequencies.

2. **Phase Tab:**
   - Displays the phase response of the filter, which shows how the filter affects the phase of different frequencies.

3. **Group Delay Tab:**
   - Shows the group delay of the filter, which is useful for understanding the phase distortion introduced by the filter.

### Example Images

![Low-Pass Filter](https://github.com/your-username/your-repository-name/raw/main/images/low-pass-filter.png)
*Low-Pass Butterworth Filter Example*

![High-Pass Filter](https://github.com/your-username/your-repository-name/raw/main/images/high-pass-filter.png)
*High-Pass Butterworth Filter Example*

![High-Pass Filter Settings](https://github.com/your-username/your-repository-name/raw/main/images/high-pass-filter-settings.png)
*High-Pass Filter Settings*

### Butterworth Filters

Butterworth filters are used in this blockset due to their characteristics:

- **Maximal Flatness:** The frequency response in the pass band is maximally flat, meaning there are no ripples, and the amplitude response is as smooth as possible.
- **Monotonic Response:** The magnitude response is monotonic (non-oscillatory) in both the pass band and stop band, ensuring stability and predictability.
- **Phase Response:** Although not linear, the phase response is relatively smooth, preserving the waveform shape of signals within the pass band.

### Additional Information

- Butterworth filters are ideal for audio applications due to their smooth response.
- They can be used to implement Linkwitz-Riley filters, which are common in audio crossover applications.
- More information on Butterworth filters can be found on [Wikipedia](https://en.wikipedia.org/wiki/Butterworth_filter).
- More information on Linkwitz-Riley filters can be found on [Wikipedia](https://en.wikipedia.org/wiki/Linkwitz%E2%80%93Riley_filter).

### Usage Tips

- **Adjusting Cutoff Frequency:** Drag the red square anchor on the frequency response curve to adjust the cutoff frequency. The cutoff frequency is where the filter's response is -3 dB from the pass band level.
- **Filter Slopes:** Choose the appropriate slope for your application. Higher slopes provide steeper attenuation, which can be useful for more precise frequency control.
- **Bypass Mode:** Use the bypass mode when you do not want any filtering applied to the signal. This allows the signal to pass through unaltered.

This sub-window provides powerful tools for shaping the audio signal, making it an essential part of the input equalization process.
