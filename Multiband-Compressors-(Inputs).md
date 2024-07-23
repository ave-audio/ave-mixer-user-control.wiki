# Multiband Compressors

The Multiband Compressor Blockset is designed to control the dynamic range of audio signals across different frequency bands. By dividing the audio signal into multiple frequency bands and applying compression independently to each band, it allows for more precise and transparent control of the audio dynamics. Below is an overview of the various components and functionalities of the Multiband Compressor Blockset.

## Components of the Multiband Compressor Panel

### Input Channel
- **Description**: It represents the input channel.
- **Usage**: Corresponds to the physical input channel on the mixer. Click on the input channel name to edit and rename it.

### Low Frequency [Hz]
- **Description**: Sets the cutoff frequency for the low band, which defines the upper limit of the low-frequency range.
- **Usage**: Enter the desired frequency value in Hz.

### High Frequency [Hz]
- **Description**: Sets the cutoff frequency for the high band, which defines the lower limit of the high-frequency range.
- **Usage**: Enter the desired frequency value in Hz.

### Output Level [dB]
- **Description**: Adjusts the overall output level of the compressed signal.
- **Usage**: Enter the desired output level in dB.

## Band-Specific Controls

Each band (Low, Mid, High) has its own set of controls:

### Activity Indicator
- **Description**: Visual indication of whether the compressor is actively reducing the gain of the signal in the respective band.
- **Usage**: Monitor the indicator to see if the compressor is engaged for the band.

### Insert I/O
- **Description**: Used to enable or disable the compressor on the respective band.
- **Usage**: Toggle the button to turn the compressor on or off for the selected band.

### Threshold [dB]
- **Description**: Sets the level above which the compressor starts to reduce the signal's gain for the respective band.
- **Usage**: Enter the desired threshold value in dB.
- **Reference**: [Threshold (Wikipedia)](https://en.wikipedia.org/wiki/Dynamic_range_compression#Threshold)

### Ratio [N:1]
- **Description**: Determines the amount of gain reduction applied to the signal that exceeds the threshold for the respective band.
- **Usage**: Enter the ratio value indicating how much the signal is reduced. For example, a 2:1 ratio means that for every 2 dB above the threshold, the output will increase by 1 dB.
- **Reference**: [Compression Ratio (Wikipedia)](https://en.wikipedia.org/wiki/Dynamic_range_compression#Ratio)

### Post Gain [dB]
- **Description**: Adjusts the output level after compression has been applied to the respective band.
- **Usage**: Enter the post gain value in dB to compensate for the reduction in level caused by compression.

### Attack Time [ms]
- **Description**: The time it takes for the compressor to start reducing the gain after the signal exceeds the threshold for the respective band.
- **Usage**: Enter the attack time value in milliseconds.
- **Reference**: [Attack and Release (Wikipedia)](https://en.wikipedia.org/wiki/Dynamic_range_compression#Attack_and_release)

### Release Time [ms]
- **Description**: The time it takes for the compressor to stop reducing the gain after the signal drops below the threshold for the respective band.
- **Usage**: Enter the release time value in milliseconds.
- **Reference**: [Attack and Release (Wikipedia)](https://en.wikipedia.org/wiki/Dynamic_range_compression#Attack_and_release)

### Gain Reduction (G.R.) Meter [dB]
- **Description**: Displays the amount of gain reduction being applied by the compressor for the respective band.
- **Usage**: Observe the meter to see the current level of gain reduction in dB.
- **Reference**: [Dynamic Range Compression (Wikipedia)](https://en.wikipedia.org/wiki/Dynamic_range_compression)

## Features
- **Multiband Control**: The compressor allows for independent compression settings for low, mid, and high-frequency bands, providing more precise and transparent dynamic control.
- **Flexible Configuration**: Adjustable threshold, ratio, post gain, attack time, and release time parameters for each band allow for fine-tuning of the compressor's response.
- **Visual Feedback**: Activity indicators and gain reduction meters for each band provide real-time feedback on the compressor's operation, making it easier to understand and adjust settings.

## Notes on Using the Multiband Compressor

### De-Essing
De-essing is a technique used to reduce sibilance, which is the excessive "s" and "sh" sounds in vocal recordings. These sounds are typically found in the higher frequency ranges. By using the multiband compressor to target only the high-frequency band, you can effectively reduce sibilance without affecting the overall sound quality of the vocal.

**Steps for De-Essing:**
1. **Set the High Frequency Band**: Identify the frequency range where sibilance occurs (typically between 4 kHz and 10 kHz) and set the high-frequency cutoff accordingly.
2. **Adjust Threshold and Ratio**: Lower the threshold and increase the ratio for the high band to compress the sibilant frequencies when they become too prominent.
3. **Fine-Tune Attack and Release**: Set a fast attack time to catch the sharp sibilant sounds quickly and a moderate release time to avoid abrupt changes in gain reduction.

### Dynamic Filtering
Dynamic filtering involves using compression to control the frequency content of an audio signal dynamically. This technique can be used to make certain frequency ranges more or less prominent depending on the dynamics of the signal.

**Steps for Dynamic Filtering:**
1. **Set Frequency Bands**: Divide the signal into appropriate frequency bands that you want to control dynamically.
2. **Adjust Compression Settings**: For each band, set the threshold, ratio, attack, and release times based on the desired dynamic behavior. For example, you might want the low-frequency band to be more compressed during loud passages to prevent it from overpowering the mix.
3. **Use Post Gain**: Adjust the post gain for each band to ensure a balanced output after compression. This allows you to emphasize or de-emphasize specific frequency ranges dynamically.

