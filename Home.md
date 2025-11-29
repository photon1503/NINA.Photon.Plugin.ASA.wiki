# ASA Tools for N.I.N.A. Plugin

A plugin for [N.I.N.A.](https://nighttime-imaging.eu/) (Nighttime Imaging 'N' Astronomy) designed to enhance automation workflows for ASA mounts. This plugin provides sequence items and triggers for controlling MLPT workflows, equipment management, and error handling.

---

## Features

### MLPT Path Generation System

 - Automatically calculates optimal tracking paths for your specific observation parameters
 - Integrates directly with AutoSlew
 - Supports both interactive and fully automated sequencing modes
###  Sequence items
 - MLPT Control: Start/Stop MLPT tracking.
 - Motor Control: Power telescope motors on or off.
 - Fan Control: Turn telescope fans on or off.
 - Cover Control: Open or close telescope covers.
 - Update Autoslew with current weather information for refraction correction
### Triggers
 - Relax Slews after a given time
 - Detect errors from AutoSlew.
 - Automatically create new MLPT paths after:
    - A meridian flip.
    - When the next exposure is longer than the remaining MLPT time
    - A set period of time.
 - Automatic re-center after MLPT and Relax Slews

### Pointing Model Generation

Create new pointing model and generate POX file for further calculation in Autoslew.

---
# System requirements


| Component          | Requirement                          |
|--------------------|--------------------------------------|
| N.I.N.A. Version   | 3.1.0 or later                      |
| AutoSlew           | 5.2.4.8  or higher         |
|           | 7.2.5.0  or higher for MLPT        |
| Operating System   | Windows 10/11 (64-bit)              |
| .NET Runtime       | Version 8.0                         |

> All MLPT commands requires Autoslew 7.1.4.5 or higher.

---
# Installation

## Manual Installation

1. Download latest version from https://github.com/photon1503/NINA.Photon.Plugin.ASA/releases
1. Close NINA
2. Copy DLLs to: %localappdata%\NINA\Plugins\3.0.0\ASA Tools


---
# Other tools
## Refraction weather data update

To send current weather data (temperature, humidity, pressure) to Autoslew, you can use the instruction "Weather Update" and the trigger "Weather Update After xx min".

## Rotator limit trigger

This trigger will flip the rotator by 180°, if it would hit the (hardware) limit before the next exposure. Needed only for AltAz mounts there the rotator is also the derotator.

## Mount dither

The mount dither trigger is similiar to the standard *Dither After* trigger, but will always use the mount for dithering. 

Useful for users who are using PHD2 for autoguiding but want to use the mount for dithering.

Note: The thresholds for pulse guide settlings can be found in Autoslew (PulseGuide Tolerance and Maximum Wait Time)
![alt text](image-1.png)

---
# MLPT Integration

## Interactive Mode Operation

> Tip: It's highly recommended to use the Interactive Mode to test MLPT performance before proceeding with the instructions in the Advanced Sequencer.
> Make sure to check your star eccentricity (using Hocus Focus) before and after running MLPT.

![image](https://github.com/user-attachments/assets/0e3b646e-f132-47d5-a3e0-b26e66122862)


1. **Initial Setup**  
Select MLPT as your tracking generator and synchronize with your telescope's current coordinates.

1. **Time Configuration**  
- **Start Time**: Typically set to "Now" with zero offset  
- **End Time**: "Now" plus your desired tracking duration (max 90 minutes recommended)  

1. **Spatial Parameters**  
Configure Right Ascension interval spacing (5° recommended for most use cases).

1. **Execution**  
Generate and validate your tracking points before final implementation.

## Advanced Sequencer Integration
For fully automated workflows, the plugin integrates seamlessly with N.I.N.A.'s Advanced Sequencer:


###  Trigger Automation
 - MLPT Flip Handling: Generate a new MLPT path after a meridian flip.
 - MLPT After Time: Recreate the tracking path after a set duration.
 - MLPT Restart If Exceeds: Start MLPT if the next exposure is longer then the remaining MLPT time left.
 - Error Handling: Run fallback sequences in response to software or hardware errors.
![image](https://github.com/user-attachments/assets/95087a40-026a-4eef-aa27-b1e4ff89afc5)


### Key implementation notes:

* The "MLTP Start" instruction must be placed within a Target Container to properly inherit coordinate information

* The mount should already be positioned on your target before sequence execution

### Path Generation Workflow
 1. Initial Calculation
The system computes tracking paths using:

    - Current equatorial coordinates
    - Meridian flip limit
    - Horizon limits

 1. Mount Movement

    The mount will slew to the last point of the MLPT path, to have the telescope balanced already. It will not take an image. It will then slew back and start with the images along the tracking path and again return to the starting position when finished.

 2. Typical path generation takes approximately 1-2 minutes for a 90-minute tracking duration

The MLPT path can be tracked, also when it was started using Advanced Sequencer, in the ASA Tools tab.
![image](https://github.com/user-attachments/assets/87b965ec-479e-4c10-850b-2e59bfbd7b4f)

### Status Monitoring
A Yellow LPT Button in Autoslew confirms successful data receipt.
![image](https://github.com/user-attachments/assets/e70b0d75-edec-4ebc-8222-a77bab648fe9)


---
## Dome 

This plugin will turn off some dome settings in NINA and turn them back to their intial state when finished. Please **do not** interfear with these settings while MLPT or pointing model is running.

You can stop the MLPT/pointing model process anytime by clicking on the stop button (either in interactive mode or in advanced sequencer).

This plugin does also explicitly respect the pierside of the mount and synchronizes the shutter accordingly.

[![Demo Video](https://img.youtube.com/vi/mxii6FCW5C8/0.jpg)](https://www.youtube.com/watch?v=mxii6FCW5C8)

---

## Sequence Example

| **Section**               | **Details**             | **Comments / Notes**                      |
|---------------------------|--------------------------|--------------------------------------------|
| **Sequence Start Area**   | Motor On                 | Initialize mount tracking                  |
|                           | Fans On                  | Start cooling system if needed             |
|                           | Covers Open              | Open telescope covers       |
| **Sequential Instruction Set** |                      |                                            |
| **Triggers**              | MLPT If Exceeds          | Dynamic based on MLPT duration                     |
|                           | MLPT After Flip          | Triggered after meridian flip              |
| **Loop Conditions**       | As needed                | Define based on target visibility or time  |
| **Instructions**          | Slew to                  | Target coordinates                         |
|                           | MLPT Start               | Set duration and RA intervalt |
|                           | Take images (...)        | Define exposure time, binning, filters, etc|
| **Sequence End Area**     | Fans Off                 | Turn off cooling system                    |
|                           | Covers Close             | Close telescope covers      |
|                           | Motor Off                | Power down mount                           |


  
![alt text](image.png)

## Target Scheduler

For Target Scheduler, please drag your MLPT triggers into the parent container (same as i.e. AF after time)

To start MLPT, drag your **MLPT Start** sequence item into the TS custom event container "Before New Target Instructions".