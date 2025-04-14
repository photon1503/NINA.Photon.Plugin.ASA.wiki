# ASA Tools for N.I.N.A. Plugin

A plugin for [N.I.N.A.](https://nighttime-imaging.eu/) (Nighttime Imaging 'N' Astronomy) designed to enhance automation workflows for ASA mounts. This plugin provides sequence items and triggers for controlling MLPT workflows, equipment management, and error handling.

---

## Features

1. MLTP Path Generation System

 - Automatically calculates optimal tracking paths for your specific observation parameters
 - Integrates directly with AutoSlew
 - Supports both interactive and fully automated sequencing modes

2. Pointing Model Generation
3. Sequence items
 - Motor control
 - Fan control
 - Cover control

# System requirements

| Component          | Requirement                          |
|--------------------|--------------------------------------|
| N.I.N.A. Version   | 3.1.0 or later                      |
| AutoSlew           | 5.2.4.8  or higher         |
| Operating System   | Windows 10/11 (64-bit)              |
| .NET Runtime       | Version 8.0                         |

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

# MLTP Integration

## Interactive Mode Operation

![ASA Tools Interface](media/image2.png)
![image](https://github.com/user-attachments/assets/0e3b646e-f132-47d5-a3e0-b26e66122862)


1. **Initial Setup**  
Select MLTP as your tracking generator and synchronize with your telescope's current coordinates.

2. **Time Configuration**  
- **Start Time**: Typically set to "Now" with zero offset  
- **End Time**: "Now" plus your desired tracking duration (max 90 minutes recommended)  

3. **Spatial Parameters**  
Configure Right Ascension interval spacing (5° recommended for most use cases).

4. **Execution**  
Generate and validate your tracking points before final implementation.

## Advanced Sequencer Integration
For fully automated workflows, the plugin integrates seamlessly with N.I.N.A.'s Advanced Sequencer:
![Sequencer Integration](media/image3.png)

Key implementation notes:

* The "MLTP Start" instruction must be placed within a Target Container to properly inherit coordinate information

* The mount should already be positioned on your target before sequence execution

* Typical path generation takes approximately 1-2 minutes for a 90-minute tracking duration



## Path Generation Workflow
1. Initial Calculation
The system computes tracking paths using:

 - Current equatorial coordinates

 - User-defined duration limits

 - Mechanical characteristics of your specific mount

2. Safety Validation
Paths automatically adjust for:

- Meridian flip positions

- Horizon limits

3. Mount Movement
Implements two-stage motion protocol:

```mermaid
graph TD
  A[Start Position] --> B[Final Position Test]
  B --> C[Return to Start]
  C --> D[Begin Tracking]
```
### Status Monitoring
Visual indicators in AutoSlew provide real-time feedback:

* Yellow LPT Button: Confirms data receipt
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