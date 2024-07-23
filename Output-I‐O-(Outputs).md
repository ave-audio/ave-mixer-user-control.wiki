## Peak Meters

The Peak Meters (Outputs) Blockset provides real-time monitoring of the peak levels for multiple output channels. This blockset is essential for ensuring that audio signals remain within the desired range, preventing distortion and maintaining optimal audio quality.

### Components of the Peak Meters Panel

Each output channel has dedicated controls and indicators for easy and precise monitoring:

#### Output Channels
- **Description**: Each column represents an output channel, such as `Output1`, `Output2`, etc. Users can change the name of the output channel to better reflect its purpose or location.
- **Usage**: Corresponds to the physical output channels on the mixer. Click on the output channel name to edit and rename it.

#### Clipping Indicator
- **Description**: An LED indicator that lights up when the output signal level exceeds the maximum allowable threshold, indicating clipping.
- **Usage**: Monitor the clipping indicator to ensure that the output signal is not distorting. Adjust the output level if the indicator lights up.

#### Peak Level Meter
- **Description**: A vertical bar meter that displays the peak level of the output signal in decibels relative to full scale (dBFS). The meter displays real-time peak levels ranging from -100 dBFS to +10 dBFS.
- **Usage**: Observe the peak level meter to monitor the output signal level. Ensure that the peak levels stay within the desired range to maintain audio quality.

### Tips for Optimal Use

- **Avoid Clipping**: Always monitor the peak levels to ensure they do not enter the clipping zone. Adjust the input gain accordingly.
- **Calibration**: Regularly calibrate your input levels to maintain optimal signal quality and avoid distortion.
- **Peak vs. RMS**: Remember that this blockset measures peak levels, which can help identify short, intense bursts of signal that RMS meters might miss.

### Troubleshooting

- **Persistent Clipping**: If the clipping indicator is frequently lighting up, reduce the input gain or check the source signal for excessive levels.

### Additional Information

- Learn more about [decibels relative to full scale (dBFS)](https://en.wikipedia.org/wiki/DBFS).
- Understand the importance of [audio peak meters](https://en.wikipedia.org/wiki/Peak_programme_meter).