# Auto-Mixers

The Auto-Mixers (Inputs) Blockset provides automatic mixing capabilities across all series of digital mixers. This blockset dynamically manages the gain and threshold levels of multiple input channels, ensuring that active microphones are amplified while minimizing background noise and preventing acoustic feedback. It is particularly useful in environments with multiple microphones, such as conferences, panel discussions, churches, and broadcast settings.

By reducing the number of open microphones at any given time, auto-mixers help to:
- Prevent feedback
- Reduce amplified ambient noise
- Minimize the generation of comb filters, which can degrade sound quality

For a deeper understanding of the advanced features of auto-mixers, refer to the sections on:
- [Adaptive Threshold](#adaptive-threshold)
- [Number of Open Microphones (NOM) Gain](#number-of-open-microphones-nom-gain)
- [Comb Filtering Effect](#comb-filtering-effect).

### Note:

**For auto-mixer proper working, best microphone level range is between -40 dBFS and -10 dBFS on Input Peak Level Meter.**

**Make sure you get the right gain on the analog input gain control.**

## Components of the Auto-Mixers (Inputs) Panel

Each input channel has its own dedicated controls and indicators, designed for intuitive and precise adjustments:

### Input Channels
- **Description**: Each column represents an input channel, such as `Input1`, `Input2`, etc.
- **Usage**: Corresponds to the physical output channels on the mixer. Click on the input channel name to edit and rename it.

### Selecting Indicator
- **Description**: Indicates whether the channel is currently selected by the auto-mixer.
- **Usage**: Monitor this indicator to see which channels are active.

### Insert I/O
- **Description**: Used to enable or disable the auto-mixer on the respective input channel.
- **Usage**: Toggle the button to turn the auto-mixer on or off for the selected input.

### Hold Time [ms]
- **Description**: The time period the auto-mixer will keep the channel active after the signal drops below the threshold.
- **Usage**: Enter the desired hold time in milliseconds.

### Attenuation [dB]
- **Description**: The amount of gain reduction applied when the channel is not active. Attenuation values come in steps of 0.5 dB, and it is suggested to set an attenuation between -20 dB and -30 dB. This range contributes to having more microphone presence without complete cut-off.
- **Usage**: Enter the attenuation level in dB.

### NOM Gain
- **Description**: NOM (Number of Open Microphones) gain adjustment compensates for the number of active microphones, maintaining consistent overall gain. The system automatically reduces the overall gain by a specific amount to prevent feedback and manage the sound level when multiple microphones are active.
- **Usage**: Toggle the NOM gain on or off.

### Priority
- **Description**: Sets the priority level for the input channel, determining its importance relative to other channels.
- **Usage**: Enter the priority level. A lower number indicates higher priority.

## Additional Aspects of Auto-Mixer Usage

### Adaptive Threshold

The auto-mixer dynamically computes the threshold for each input channel in an adaptive manner. This adaptive threshold allows the system to track changes in the background noise level within the environment, ensuring reliable operation of the gating mechanism.

#### How Adaptive Threshold Works:
1. **Background Noise Analysis**: The auto-mixer continuously monitors the background noise level in the environment.
2. **Dynamic Adjustment**: The threshold for each channel is adjusted dynamically based on the analyzed background noise level. This ensures that the threshold remains just above the noise floor, preventing false gate openings and ensuring that only intentional sounds activate the microphone.
3. **Real-Time Response**: As the background noise level changes, the adaptive threshold adjusts in real-time to maintain optimal performance.

#### Benefits of Adaptive Threshold:
- **Prevents False Activations**: By tracking and adjusting to background noise, the adaptive threshold prevents unintentional sounds from triggering the microphone.
- **Consistent Performance**: Ensures reliable gating even in environments with fluctuating noise levels.
- **Enhanced Audio Quality**: Minimizes background noise and ensures that only desired sounds are amplified.

### Number of Open Microphones (NOM) Gain

The NOM gain adjustment is a critical feature that helps maintain consistent audio levels when multiple microphones are active. As the number of open microphones increases, the overall system gain must be reduced to prevent feedback and manage the sound level effectively. This reduction is calculated as follows:

1. **NOM Attenuation**: For every doubling of the number of open microphones, the system gain is reduced by 3 dB. This is represented by the formula:
   
   $\text{NOM Attenuation (dB)} = 10 \log_{10}(\text{NOM})$

   where NOM is the number of open microphones.
2. **Automatic Gain Reduction**: The auto-mixer automatically inserts the necessary attenuation to ensure that the total system gain remains constant, regardless of the number of active microphones.

### Comb Filtering Effect

Comb filters are generated from overlapping mic signals. For example, if a sound source is picked up by two microphones, the difference in the distances from the sound source to each microphone creates a time difference; in other words, a phase difference. When these two mic signals are mixed together, a comb-shaped filter is generated, which reduces the sound quality.

#### Explanation of Comb Filtering:
- **Time and Phase Differences**: When sound waves arrive at two microphones at slightly different times, the phase difference between the waves causes some frequencies to cancel out while others are reinforced. This results in a series of peaks and dips in the frequency response, resembling the teeth of a comb, hence the name "comb filter."
- **Sound Quality Degradation**: The comb filter effect can significantly degrade the clarity of the sound, making speech and other audio signals sound hollow or phasey. This is particularly problematic in environments where clear communication is essential.

## Features

- **Automatic Mixing**: Dynamically manages multiple microphones, ensuring active ones are amplified.
- **Adaptive Threshold**: Tracks and adjusts to changes in background noise, preventing false gate openings.
- **Priority Control**: Allows certain microphones to take precedence based on assigned priority levels.
- **NOM Gain Compensation**: Adjusts overall gain based on the number of active microphones, maintaining consistent audio levels.
- **Reduction of Comb Filtering**: Minimizes the generation of comb filters by reducing the number of open microphones, thereby improving sound quality.

This setup allows for a comprehensive and user-friendly approach to managing audio levels and dynamics across multiple input channels, making it an essential component for various audio mixing scenarios.
