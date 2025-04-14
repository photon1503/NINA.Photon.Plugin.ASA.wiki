# ASA Tools for N.I.N.A. Plugin

A plugin for [N.I.N.A.](https://nighttime-imaging.eu/) (Nighttime Imaging 'N' Astronomy) designed to enhance automation workflows for ASA mounts. This plugin provides sequence items and triggers for controlling MLPT workflows, equipment management, and error handling.

---

## Features

### Core Tools
- **Model Building**: Generate pointing models for telescope alignment.
- **MLPT Building**: Create and manage Meridian Line Permanent Tracking (MLPT) workflows.

### Sequence Items
- **MLPT Control**:
  - Start/Stop MLPT tracking sequences.
- **Equipment Management**:
  - Turn fans on/off.
  - Open/close telescope covers.
  - Power telescope motors on/off.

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