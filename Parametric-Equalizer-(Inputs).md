# Parametric Equalizer

The Parametric Equalizer panel allows users to adjust the frequency response of audio signals by manipulating several parameters for each band. Below are the components and functionalities available in this panel:

## Components of the Parametric Equalizer Panel

### Band Selection
- **Description**: Allows selection of the equalizer band (1 to 8) to adjust.
- **Usage**: Select the desired band from the dropdown menu.

### Frequency [Hz]
- **Description**: Sets the center frequency (f0) of the selected band.
- **Usage**: Enter the frequency value in Hz. Dragging the red square anchor on the frequency response curve can also adjust this value.

### Gain [dB]
- **Description**: Adjusts the gain for the selected frequency band.
- **Usage**: Enter the gain value in dB.

### Bandwidth [oct]
- **Description**: Sets the bandwidth of the selected band in octaves.
- **Usage**: Enter the bandwidth value in octaves. This bandwidth is computed with respect to the magnitude at the resonance frequency and is symmetric for both peak and notch filter settings.

### Filter Copy
- **Description**: Allows copying the current filter settings to other channels or inputs.
- **Usage**: Click the "Filter Copy" button.

### Sub-Window Tabs
- **Magnitude**: Displays the magnitude response of the equalizer.
- **Phase**: Displays the phase response of the equalizer.
- **Group Delay**: Displays the group delay of the equalizer.

### Control Buttons
- **Band Bypass**: Bypasses the selected band.
- **Band Flat**: Resets the selected band to default flat settings.
- **EQ Bypass**: Bypasses the entire equalizer.
- **EQ Flat**: Resets all bands to default flat settings.
- **Close**: Closes the Parametric Equalizer window.

## Features
- **Filter Type**: The filters available are PEQ (Peak or Notch). The PEQ filters allow for precise control of the audio signal's frequency response by boosting (peak) or attenuating (notch) specific frequency bands.
- **Interactive Adjustment**: Users can drag the red square anchor on the frequency response curve to adjust the center frequency (f0) and bandwidth (BW), providing an intuitive way to fine-tune the audio signal.
- **Detailed Control**: Provides precise control over frequency, gain, and bandwidth for each band.
- **Visualization**: Graphical representation of the magnitude, phase, and group delay responses.

### PEQ Filters
- **Peak Filter**: Boosts frequencies around the center frequency (f0).
- **Notch Filter**: Attenuates frequencies around the center frequency (f0). The bandwidth is computed with respect to the magnitude at the resonance frequency and is symmetric for both peak and notch filters.
