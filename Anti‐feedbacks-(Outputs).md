## Anti-feedbacks

The Anti-feedbacks (Outputs) Blockset provides control over the feedback suppression settings for multiple output channels. This blockset is essential in live sound and broadcast environments where feedback can be a significant issue, ensuring clean and clear audio output by automatically detecting and reducing feedback.

### Overview

Audio feedback (also known as acoustic feedback, simply as feedback, or the Larsen effect) is a special kind of positive feedback which occurs when a sound loop exists between an audio input (for example, a microphone or guitar pickup) and an audio output (for example, a loudspeaker).

When acoustical feedback occurs in a sound system, it is because the gain of the system is too high. Feedback will occur at specific frequencies before others; these are the frequencies with the most gain. If the gain at only these specific frequencies is reduced, then the system can operate with more overall gain before it feeds back, without a perceptible difference in tonal quality.

The antifeedback algorithm inside the mixer unit discriminates accurately between feedback and non-feedback sounds (speech and music). When this algorithm detects feedback, it inserts a -3 dB, 1/11 octave (Q = 16) notch filter into the audio path to reduce the gain at the frequency which is feeding back. If the feedback does not stop, the filter depth is increased in -0.5 dB steps (up to -20 dB) until the feedback stops.

The antifeedback algorithm could assign up to 5 notch filters. The number of outputs featuring the anti-feedback function depends on the digital mixer device model. Please refer to the device's datasheet for specific details.

The antifeedback filtering chain is composed of two types of notch filters: AUTO and MANUAL.

#### AUTO Filters

AUTO filters are managed automatically by the identification feedback algorithm, which inserts them at detected feedback frequencies. AUTO filters have a fixed bandwidth equal to 1/11 octave, narrow enough to remove feedback effectively and preserve audio quality.

In case all AUTO notch filters are set and a new feedback frequency is detected, the antifeedback will remove the oldest AUTO filter to reassign it at the new critical frequency.

AUTO filters can be locked by switching their filter mode from AUTO to MANUAL. In such a case, their setup is saved with the preset storing operation.

AUTO filters would be appropriate in a system that has several non-stationary wired/wireless microphones.

#### MANUAL Filters

MANUAL filters are settable by the user, typically at the end of the “Ring-Out” setup procedure (see below), and their configuration is saved with the preset storing operation.

Notch attenuation is choosable in the range from 0 dB to -20 dB while notch bandwidth is selectable between 6.67 and 0.014 octaves (Q = 0.1 and Q = 100 respectively).

MANUAL filters would be suitable in a sound system which has fixed microphone and loudspeaker locations. In this type of system, most feedback frequencies are defined by the room size and the microphone and loudspeaker placement and will not change appreciably.

### Components of the Anti-feedbacks Panel

Each output channel has dedicated controls and indicators for easy and precise adjustments:

#### Output Channels
- **Description**: Each column represents an output channel, such as `Output1`, `Output2`, etc. Users can change the name of the output channel to better reflect its purpose or location.
- **Usage**: Corresponds to the physical or logical output channels on the mixer. Click on the output channel name to edit and rename it.

#### Insert I/O
- **Description**: A button to enable or disable the anti-feedback function on the respective output channel.
- **Usage**: Click the button to toggle the anti-feedback function on or off. The button will light up when the function is enabled.

#### Settings
- **Description**: A button to open the anti-feedback settings panel.
- **Usage**: Click the "Open" button to access and adjust the detailed settings for the anti-feedback function on the respective output channel.

## Anti-feedback Settings Sub-Window

The Anti-feedback Settings Sub-Window provides detailed configuration options for the notch filters applied to each output channel. This sub-window offers several controls to fine-tune the feedback suppression to achieve the desired audio processing.

### Filter Selection
- **Description**: Select the specific filter to configure from a list of available filters.
- **Usage**: Choose the filter number from the dropdown menu (e.g., 1, 2, 3, 4, 5).

### Filter Mode
- **Description**: Select the mode of operation for the selected filter.
  - **Auto**: Automatically detects and adjusts to suppress feedback.
  - **Manual**: Allows manual configuration of the filter settings.
- **Usage**: Choose the filter mode from the dropdown menu.

### Frequency (Hz)
- **Description**: Set the center frequency for the notch filter.
- **Usage**: Enter the desired frequency in Hz only in manual mode. In auto mode, the frequency is automatically adjusted.

### Attenuation (dB)
- **Description**: Set the attenuation level for the notch filter.
- **Usage**: Enter the desired attenuation in dB only in manual mode. In auto mode, the attenuation is automatically adjusted.

### Bandwidth (oct)
- **Description**: Set the bandwidth of the notch filter in octaves.
- **Usage**: Enter the desired bandwidth in octaves only in manual mode. In auto mode, the bandwidth is automatically adjusted.

### Graphical Display
- **Description**: The graphical display shows the magnitude response of the selected filter settings. Users can monitor the notch filter assignments on the magnitude display during real-time operations and see how much the notch filters attenuate different frequencies.

### Practical Applications

- **Live Sound**: Automatically detect and suppress feedback in live sound environments, ensuring clear audio output.
- **Broadcast and Recording**: Reduce feedback during recording or live broadcast to maintain sound quality.
- **Public Address Systems**: Prevent feedback in PA systems used in venues like auditoriums, conference rooms, and churches.

### Additional Information

- More information on [audio feedback](https://en.wikipedia.org/wiki/Audio_feedback).
- Learn about [notch filters](https://en.wikipedia.org/wiki/Band-stop_filter).
- Details on [acoustic feedback](https://en.wikipedia.org/wiki/Acoustic_feedback).

This setup allows for comprehensive and user-friendly management of feedback suppression across multiple output channels, making it an essential component for various audio mixing scenarios.
