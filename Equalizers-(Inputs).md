# Equalizers (Inputs)

The Equalizers (Inputs) blockset provides several audio processing options for each input channel, including anti-hum filters, low-pass/high-pass filters, and parametric equalization. This blockset allows fine-tuning of the audio signal before it proceeds to other stages in the mixer.

## Controls and Indicators

Each input channel (Input1, Input2, etc.) has the following controls and indicators:

1. **Channel Header:**
   - **Editable Label:** Users can type the name of the channel, modifying the header at the very top part (e.g., "Micro #1").

2. **Anti Hum Filter:**
   - **Label:** Displays the fixed anti-hum frequency (e.g., "160 Hz").
   - **Toggle Button:** Turns the anti-hum filter on or off. The button lights up when selected, indicating that the anti-hum filter is active (as shown in the image below).
   - **Description:** The anti-hum filter is a high-pass filter of the second order with a slope of 12 dB per octave. Its cutoff frequency is fixed at 160 Hz (at -3 dB), making it ideal for removing hum noise typically caused by power line interference.

3. **Low-Pass/High-Pass Filter:**
   - **Button:** Opens a sub-window with controls to configure the low-pass and high-pass filters. Detailed information can be found in the [Low-Pass/High-Pass Filter Sub-Window](Low-Pass-High-Pass-Filter-Sub-Window) section.
   - **Note:** The label does not display the status of this blockset.

4. **Parametric EQ:**
   - **Button:** Opens a sub-window with controls to configure the parametric equalizer. Detailed information can be found in the [Parametric EQ Sub-Window](Parametric-EQ-Sub-Window) section.
   - **Note:** The label does not display the status of this blockset.

## Usage Tips

- **Anti Hum Filter:** Use the anti-hum filter to remove hum noise typically caused by power line interference. Common frequencies are 50 Hz and 60 Hz, depending on the region. This filter has a fixed frequency of 160 Hz and a second-order design with a slope of 12 dB per octave.
- **Low-Pass/High-Pass Filters:** Use these filters to remove unwanted high or low frequencies from the audio signal. Adjust the cutoff frequency to target the specific range you want to filter out. The Butterworth filter design ensures a smooth frequency response with minimal phase distortion, characterized by a maximally flat pass band and monotone frequency response. These filters are ideal for audio applications and can be used to implement the Linkwitz-Riley filter, commonly used in audio crossovers.
- **Parametric EQ:** Use the parametric equalizer to adjust specific frequencies. This can be useful for fine-tuning the audio signal, correcting room acoustics, or shaping the tone of the input.

### Butterworth Filters

Butterworth filters are characterized by:
- **Maximal Flatness:** Butterworth filters have a maximally flat frequency response in the pass band, meaning there are no ripples and the amplitude response is as smooth as possible.
- **Monotonic Response:** The magnitude response of a Butterworth filter is monotonic (non-oscillatory) in both the pass band and stop band, which makes it very stable and predictable.
- **Phase Response:** Although not linear, the phase response of Butterworth filters is relatively smooth, which helps in preserving the waveform shape of signals within the pass band.

More information on Butterworth filters can be found on [Wikipedia](https://en.wikipedia.org/wiki/Butterworth_filter).

### Linkwitz-Riley Filters

Linkwitz-Riley filters, which can be constructed using Butterworth filters, are characterized by:
- **Flat Summation:** When used in a crossover network, Linkwitz-Riley filters of the same order sum to a flat amplitude response, which means that there is no amplitude dip at the crossover frequency.
- **Phase Matching:** These filters ensure that the signals are in phase at the crossover frequency, providing smooth transitions between frequency bands.

More information on Linkwitz-Riley filters can be found on [Wikipedia](https://en.wikipedia.org/wiki/Linkwitz%E2%80%93Riley_filter).

