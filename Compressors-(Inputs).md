# Compressors

The Compressor Blockset is designed to control the dynamic range of audio signals by reducing the level of loud sounds and amplifying quieter sounds, thereby achieving a more consistent and polished audio output. Below is an overview of the various components and functionalities of the Compressor Blockset.

## Components of the Compressor Panel

### Input Channels
- **Description**: Each column represents an input channel, such as `Input1`, `Input2`, etc.
- **Usage**: Corresponds to the physical output channels on the mixer. Click on the input channel name to edit and rename it.

### Insert I/O
- **Description**: Used to enable or disable the compressor on the relative input channel.
- **Usage**: Toggle the button to turn the compressor on or off for the selected input.

### Threshold [dB]
- **Description**: Sets the level above which the compressor starts to reduce the signal's gain.
- **Usage**: Enter the desired threshold value in dB.

### Ratio [N:1]
- **Description**: Determines the amount of gain reduction applied to the signal that exceeds the threshold.
- **Usage**: Enter the ratio value indicating how much the signal is reduced. For example, a 2:1 ratio means that for every 2 dB above the threshold, the output will increase by 1 dB.

### Post Gain [dB]
- **Description**: Adjusts the output level after compression has been applied.
- **Usage**: Enter the post gain value in dB to compensate for the reduction in level caused by compression.

### Attack Time [ms]
- **Description**: The time it takes for the compressor to start reducing the gain after the signal exceeds the threshold.
- **Usage**: Enter the attack time value in milliseconds.

### Release Time [ms]
- **Description**: The time it takes for the compressor to stop reducing the gain after the signal drops below the threshold.
- **Usage**: Enter the release time value in milliseconds.

### Activity Indicator
- **Description**: Visual indication of whether the compressor is actively reducing the gain of the signal.
- **Usage**: Monitor the indicator to see if the compressor is engaged.

### Gain Reduction (G.R.) Meter [dB]
- **Description**: Displays the amount of gain reduction being applied by the compressor.
- **Usage**: Observe the meter to see the current level of gain reduction in dB.

## Features
- **Dynamic Control**: The compressor provides precise control over audio signal dynamics, ensuring a balanced and consistent output.
- **Flexible Configuration**: Adjustable threshold, ratio, post gain, attack time, and release time parameters allow for fine-tuning of the compressor's response.
- **Visual Feedback**: Activity indicators and gain reduction meters provide real-time feedback on the compressor's operation, making it easier to understand and adjust settings.
