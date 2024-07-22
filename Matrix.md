# Matrix Mixer Blockset

The Matrix Mixer Blockset provides a flexible routing and level control interface for multiple input and output channels. This blockset allows you to route any input to any output, providing independent level control for each routing path. This is particularly useful in complex audio setups where you need precise control over signal distribution, such as in large venues, broadcast environments, and multi-zone audio systems.

## Components of the Matrix Mixer Panel

Each cell in the matrix represents the routing and level control between a specific input and output channel. The interface is divided into rows for inputs and columns for outputs.

### Input Channels
- **Description**: Each row represents an input channel. For example, `Input1`, `Input2`, etc.
- **Usage**: These rows correspond to the physical or logical input channels on the mixer.

### Output Channels
- **Description**: Each column represents an output channel. For example, `Output1`, `Output2`, etc.
- **Usage**: These columns correspond to the physical or logical output channels on the mixer.

### Routing Controls
- **Description**: Each cell in the matrix has two main components: a toggle button to enable/disable the routing, and a text box to set the gain level in dB.
- **Components**:
  - **Toggle Button** (`Off/On`): Used to enable or disable the routing between the respective input and output.
  - **Gain Level [dB]**: A text box that allows the user to specify the gain level for the routing path in decibels. This gain can be adjusted to balance the levels between different inputs and outputs.
- **Usage**:
  - **Enable/Disable Routing**: Click the toggle button to turn the routing on or off.
  - **Set Gain Level**: Enter the desired gain level in the text box to adjust the signal strength between the input and output channels. Gain values can be adjusted in steps of 0.5 dB.
  - **Active Channels**: Active channels are highlighted, as shown in the example image.

## Context Menu

Right-clicking on any cell in the matrix invokes a context menu with the following options:
- **Set row nodes to On**: Enables all routing nodes in the selected row.
- **Set row nodes to Off**: Disables all routing nodes in the selected row.
- **Set column nodes to On**: Enables all routing nodes in the selected column.
- **Set column nodes to Off**: Disables all routing nodes in the selected column.
- **Set all nodes to On**: Enables all routing nodes in the matrix.
- **Set all nodes to Off**: Disables all routing nodes in the matrix.

## Practical Applications

- **Flexible Routing**: Route any input to any output, allowing for complex signal distribution setups.
- **Independent Level Control**: Adjust the gain for each routing path independently, providing precise control over signal levels in different parts of the audio system.
- **Custom Mixing**: Create custom mixes for different zones, recording feeds, or broadcast outputs by adjusting the routing and levels for each input and output combination.

