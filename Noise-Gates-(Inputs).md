# Noise Gates

The Noise Gates blockset provides users with tools to manage audio signal dynamics by attenuating or muting the signal below a certain threshold. This is particularly useful in reducing background noise and ensuring a cleaner audio output. Below is a detailed breakdown of the Noise Gates panel and its functionalities.

## Components of the Noise Gates Panel

### Input Channels
- **Description**: Each column represents an input channel, such as `Input1`, `Input2`, etc.
- **Usage**: Corresponds to the physical output channels on the mixer. Click on the input channel name to edit and rename it.

### Insert I/O
- **Description**: Used to enable or disable the noise gate on the relative input channel.
- **Usage**: Select the input channel to apply the noise gate, and toggle it on or off.

### Threshold [dB]
- **Description**: Sets the level below which the noise gate will attenuate or mute the signal.
- **Usage**: Enter the desired threshold value in dB.

### Attack Time [ms]
- **Description**: The time it takes for the gate to fully open once the input signal exceeds the threshold.
- **Usage**: Enter the attack time value in milliseconds.

### Release Time [ms]
- **Description**: The time it takes for the gate to fully close after the input signal drops below the threshold.
- **Usage**: Enter the release time value in milliseconds.

### Hold Time [ms]
- **Description**: The time the gate remains open after the signal drops below the threshold before starting the release phase.
- **Usage**: Enter the hold time value in milliseconds.

### Gate Activity Indicator
- **Description**: Visual indication of whether the gate is open or closed.
- **Usage**: Monitor the gate status to see if the input signal is being passed or attenuated.

## Features
- **Dynamic Control**: The noise gate provides precise control over audio signal dynamics, helping to reduce background noise and unwanted low-level sounds.
- **Flexible Configuration**: Adjustable threshold, attack, hold, release times, and range parameters allow for fine-tuning of the gate's response.
- **Visual Feedback**: Status indicators provide real-time feedback on gate operation, making it easier to understand and adjust settings.

## Further Reading
- [Noise Gate](https://en.wikipedia.org/wiki/Noise_gate)

## Navigating to Parametric Equalizer
- For more details on the Parametric Equalizer, refer to the [Parametric Equalizer](Parametric-Equalizer) section.
