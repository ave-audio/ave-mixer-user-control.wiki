# Peak Meters (Inputs) Blockset

## Overview
The Peak Meters (Inputs) blockset provides real-time peak level monitoring for each input channel. This blockset measures the peak levels, not the RMS levels, ensuring accurate peak detection to prevent clipping and maintain audio quality. The internal full scale is set up to +10 dBFS, allowing for headroom above 0 dBFS.

### Controls and Indicators
- **Clipping Indicator:** Shows whether the input signal is clipping.
- **Peak Level Meter:** Displays the peak level in dBFS (decibels relative to full scale), ranging from -100 dBFS to +10 dBFS.

### How to Use
#### Monitoring Peak Levels
1. Each input channel is equipped with a peak level meter.
2. The peak level meter displays real-time peak levels ranging from -100 dBFS to +10 dBFS.
3. The red zone at the top of the meter indicates levels approaching clipping.

#### Clipping Indicator
1. The clipping indicator is located above the peak level meter for each input.
2. When the input signal clips, the indicator will light up to alert the user.
3. To reset the clipping indicator, reduce the input level and ensure it does not exceed 0 dBFS.

### Tips for Optimal Use
- **Avoid Clipping:** Always monitor the peak levels to ensure they do not enter the clipping zone. Adjust the input gain accordingly.
- **Calibration:** Regularly calibrate your input levels to maintain optimal signal quality and avoid distortion.
- **Peak vs. RMS:** Remember that this blockset measures peak levels, which can help identify short, intense bursts of signal that RMS meters might miss.

### Troubleshooting
- **Persistent Clipping:** If the clipping indicator is frequently lighting up, reduce the input gain or check the source signal for excessive levels.
- **Inaccurate Readings:** Ensure the peak meters are calibrated correctly. If the meters are not showing accurate levels, consider recalibrating the entire input chain.

By following these instructions, you can effectively use the Peak Meters (Inputs) blockset to monitor and manage your input signal levels.
