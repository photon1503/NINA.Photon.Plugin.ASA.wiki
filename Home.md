# ASA Tools for N.I.N.A. Plugin

A plugin for [N.I.N.A.](https://nighttime-imaging.eu/) (Nighttime Imaging 'N' Astronomy) designed to enhance automation workflows for ASA mounts. This plugin provides sequence items and triggers for controlling MLPT workflows, equipment management, and error handling.

---

## Features

- Generate pointing models for telescope alignment.
- Automatic MLTP path generation
- Integration with NINA's Advanced Sequencer
- Seamless communication with AutoSlew


# Installation

## Manual Installation

1. Download latest version from https://github.com/photon1503/NINA.Photon.Plugin.ASA/releases
1. Close NINA
2. Copy DLLs to: %localappdata%\NINA\Plugins\3.0.0\ASA Tools

### Sequence Items
- **MLPT Control**:
  - Start/Stop MLPT tracking sequences.
- **Equipment Management**:
  - Turn fans on/off.
  - Open/close telescope covers.
  - Power telescope motors on/off.

# MLTP

## Interactive Mode in ASA Tools

![ASA Tools Interface](media/image2.png)
![image](https://github.com/user-attachments/assets/0e3b646e-f132-47d5-a3e0-b26e66122862)

1. Select MLTP as Generator
2. Import current coordinates from Telescope
3. Select Start Time = Now with 0 offset
4. Select End Time = Now with your desired offset (max 90)
5. Select RA Interval (recommended 5°)
6. Click "Generate points"
7. Run the Builder by clicking the play button

## In Advanced Sequencer

![Sequencer Integration](media/image3.png)

- Drag the "MLTP Start" into your sequence (must be in a Target Container)
- The mount should already be positioned on the object
- Typical duration: ~1 minute for 90-minute path at 5° interval

### Parameters
- **Duration**: Maximum path length (ASA recommends max 90 minutes)
- **RA Interval**: Distance between points (recommended 5°)

# Technical Implementation

## Process Flow

1. **Path Generation**
   - Automatically generated when sequence executes
   - Stops at desired length, meridian flip position, or horizon

2. **Meridian Flip Position**
   - Based on AutoSlew > Limits settings
   - Safety margin: 0.1° reduction from calculated position

3. **Distance Adjustment**
   - Points adjusted for equidistant spacing
   - May differ slightly from input value

4. **Mount Movement**
   - Slew to last point first
   - Return to starting position to account for load changes

5. **Image Processing**
   - Captures and solves image at each point
   - Requires ≥3 solved images to send to AutoSlew

6. **LPT Button Behavior**
   - Turns yellow when data received
   - MLTP enabled immediately after processing

7. **Disabling MLTP**
   - Use "MLTP Stop" instruction



### Triggers
- **MLPT Flip Handling**:
  - Automate actions after a meridian flip.
- **MLPT After Time **:
  - Schedule new MLPT after a given time.
- **Error Handling**:
  - Execute fallback sequences on equipment or software errors.

---

## Usage

### Accessing the Plugin
1. Open N.I.N.A. and navigate to the **Sequencer** tab.
2. Click **Add Sequence Item** and select **ASA Tools** from the plugin dropdown.

### Configuring Sequence Items
- **MLPT Start/Stop**:
  - Add to your sequence to initiate or halt MLPT tracking.
- **Fans/Cover/Motor Control**:
  - Configure delays, safety checks, or dependencies (e.g., "Turn fans on only if temperature > 25°C").

### Setting Up Triggers
- **MLPT After Flip**:
  - Trigger actions like recentering the target or restarting imaging.
- **MLPT After Time**:
 
- **On Error**:
  - Triggers when there is a series error in Autoslew which needs manual intervention

---

## Example Workflow
```markdown
1. **Pre-Imaging Setup**:
   - Open cover → Power on motor → Start fans.
2. **MLPT Sequence**:
   - Start MLPT tracking → Begin imaging loop.
3. **Post-Flip Action**:
   - After meridian flip, recenter target using plate-solving.
4. **Safety Protocols**:
   - On error: Stop sequence, close cover, and send alert via email.