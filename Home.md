# ASA Tools for N.I.N.A. Plugin

A plugin for [N.I.N.A.](https://nighttime-imaging.eu/) (Nighttime Imaging 'N' Astronomy) designed to enhance automation workflows for ASA mounts. This plugin provides sequence items and triggers for controlling MLPT workflows, building full-sky models, equipment management, and error handling.

---

# System Requirements


| Component          | Requirement                          |
|--------------------|--------------------------------------|
| N.I.N.A. Version   | 3.2 or later                       |
| AutoSlew           | 5.2.4.8 or higher                    |
|                    | 7.2.5.0 or higher for MLPT           |
| Operating System   | Windows 10/11 (64-bit)              |
| .NET Runtime       | Version 8.0                         |

> All MLPT commands require Autoslew 7.1.4.5 or higher.
> Some triggers require NINA 3.2 or higher.

---
# Installation

## Manual Installation

1. Download latest version from https://github.com/photon1503/NINA.Photon.Plugin.ASA/releases
1. Close NINA
2. Copy DLLs to: %localappdata%\NINA\Plugins\3.0.0\ASA Tools


---
# Mount Model Builder

The model builder tab provides an interactive environment for generating sky coverage points and building a full-sky pointing model.

## Point Generators

The model builder provides the following point generation modes:

* **AutoGrid** — see below
* **Golden Spiral** — Classic full-sky spiral distribution

For MLPT (Sidereal Path) point generation, see [MLPT Integration](#mlpt-integration).

## AutoGrid

AutoGrid generates an ASA-style grid with dual-side meridian overlap. The east and west sky halves are sampled separately. Overlap points near the meridian are duplicated for both pier-side solutions. Each generated point stores a desired pier side.

Two input modes are available:

* **Desired points** — Set a target point count (3–1000). The generator distributes that many points across the visible sky.
* **RA / Dec spacing** — Define fixed spacing in degrees for both RA and Dec axes. The generator fills the visible sky at the given intervals.

### Pathing Options

AutoGrid supports two slew ordering modes:

* **Legacy Azimuth Sweep** — Traverses points in a simple azimuth sweep.
* **ASA Band Path** — Groups points into altitude bands and traverses them in an ASA-style band pattern, which improves the final model.

Enable **Show path** to visualize the planned slew order as a dotted line in both charts.

## Pier Side Enforcement

During a model build, the builder calls the ASA-specific ASCOM action `forcenextpierside` before each slew to place the mount on the correct side. If the active driver does not support this action, the builder disables it automatically and continues without interruption.

> For MLPT / Sidereal Path builds, pier-side forcing is skipped. The mount keeps its native pier-side behaviour near the meridian limits.

## Minimum Distance to Horizon

A global **Minimum distance to horizon (°)** setting keeps all generated points above a safety margin from the local horizon. This limit is applied during point generation and visibility checks, so the chart display and the actual model build always agree on which points are valid.

## Chart Features

Both the Alt/Az chart and the polar chart include the following aids:

- East/west pier-side coloring for generated points
- Celestial pole marker (**NCP** / **SCP**, hemisphere-aware) with a show/hide toggle
- Meridian limit lines with a show/hide toggle (persisted across sessions)
- High-visibility mount position marker (orange target crosshair)
- Polar chart orientation: **E** on the left, **W** on the right

## Building a Full Sky Model

Once points have been generated (via AutoGrid or Golden Spiral), you can start a full sky model build directly from the model builder tab.

> Always sync your telescope to a known position before starting a model build. A plate solve in NINA is the easiest way to do this.
> Also clear your old (current) model in Autoslew before building a new one.

### Build Process

The builder slews to each generated point, takes an exposure, and plate solves the result. The solved coordinates are compared against the expected position to produce pointing error data. When all points are processed, the results are written to a POX file that can be loaded into Autoslew to calculate the final pointing model.

### Build Options

The following settings are available in the plugin options:

* **Max concurrency** — Maximum number of plate solves that can run in parallel. Increase this if you have enough system memory and use a fast solver like ASTAP with blind solves disabled.
* **Allow blind solves** — Plate solving normally uses a narrow search radius for speed. If the pointing model is very far off (more than 30°), this fallback enables blind solving at the cost of longer build times.
* **Plate solve subframe %** — Percentage of the full camera resolution to use for plate solve exposures. An alternative to binning that increases pixel scale.
* **Builder retries** — How many times to retry when individual points fail. Only the failed points are reprocessed; previous successful solves are reused.
* **Max failed points** — If more than this many points have failed after a build iteration, no further retry is attempted.

* **Alternate directions between iterations** — Reverses the slew order on each retry iteration. This helps reduce overall scope and dome movement.

### Sorting and Dome Options

* **Minimize meridian flips** — Completes all points on one side of the meridian before crossing to the other side. If you use a dome, this can cause a large dome movement mid-build.
* **Minimize dome movement** — Orders points by calculated dome azimuth instead of scope azimuth, reducing dome travel.
* **Dome shutter width (mm)** — If set, used to determine whether the scope is pointing through the dome opening instead of relying on NINA's dome threshold setting.
* **West to East** — By default points are processed east to west. Enable this to reverse the order.

### POX Output

After a successful build, the plugin writes a POX file to `%programdata%\ASA\Sequence\`. You can configure a custom output directory in the plugin options if you are running Autoslew on a different computer or want more control over file management.

Load the generated POX file into Autoslew and calculate the model from there.

---
# MLPT Integration

MLPT (Multiple Local Pointing Tracking) generates a local pointing correction along a target's sidereal path. Unlike a full-sky model, MLPT produces a localized model that follows the target across the sky during an imaging session, improving tracking accuracy over time.

## Interactive Mode Operation

> Tip: It's highly recommended to use the Interactive Mode to test MLPT performance before proceeding with the instructions in the Advanced Sequencer.
> Make sure to check your star eccentricity (using Hocus Focus) before and after running MLPT.

![image](https://github.com/user-attachments/assets/0e3b646e-f132-47d5-a3e0-b26e66122862)


1. **Initial Setup**  
Select MLPT as your tracking generator and synchronize with your telescope's current coordinates.

1. **Time Configuration**  
- **Start Time**: Typically set to "Now" with zero offset  
- **End Time**: "Now" plus your desired tracking duration (30-120 minutes usually)
1. **Spatial Parameters**  
Configure the Right Ascension interval spacing (3-5° recommended for most use cases).
Optionally set **Path Offset** (in RA-minutes) to shift the generated sidereal path start. Negative values shift towards RA−, positive values shift towards RA+ (future).

1. **Execution**  
Generate and validate your tracking points before final implementation.
1. **Status Monitoring**
Successful data transfer from the plugin to Autoslew is visually confirmed within the Autoslew application. A yellow indicator on the LPT button signifies that the MLPT data has been received and is being actively used by the mount's tracking model.
![image](https://github.com/user-attachments/assets/e70b0d75-edec-4ebc-8222-a77bab648fe9)


### Path Generation Workflow

This section describes the process the plugin uses to generate and execute a (MLPT) tracking path.

#### Initial Calculation
The system begins by computing an optimal tracking path based on several key parameters. These include the current equatorial coordinates of the target, the user-defined meridian flip limit, and the minimum horizon limit. This ensures the generated path remains within safe and operational boundaries.

To guarantee a valid model can be created, the process includes a dynamic safety feature. If the initial calculation determines that a standard path would intersect a limit,such as the horizon or meridian, with fewer than three data points possible, the system will automatically reduce the time interval between points. This adjustment ensures the collection of sufficient data for a reliable model, even under constrained conditions.

#### Mount Movement and Execution
Following the calculation, the mount performs a preparatory movement. It first slews to the final point of the generated MLPT path. This initial slew serves to pre-balance the telescope for the entire tracking duration. No image is taken at this position. The mount then returns to the starting point to begin the actual imaging sequence, capturing images at specified intervals along the predefined tracking path. Upon completion, the mount returns to its starting position.

> During MLPT builds, pier-side forcing is not used. The mount keeps its native pier-side behaviour, which is important when tracking near the meridian limits.

#### Performance and Monitoring
A typical path generation for a 90-minute tracking duration is generally completed within one to two minutes. Once initiated, the progress of the MLPT tracking path can be monitored in real-time through the ASA Tools tab, regardless of whether the process was started via the Advanced Sequencer or interactively.
![image](https://github.com/user-attachments/assets/87b965ec-479e-4c10-850b-2e59bfbd7b4f)

#### MLPT Diagnostics Charts

After an MLPT run completes, the plugin shows RA and DE error charts (Image # vs. arcseconds) to help evaluate tracking performance.

Two chart options are available:

* **Relative**: Uses the first solved point as the zero reference. All subsequent errors are shown as drift relative to that baseline.
* **Match Y-axis scale**: Forces both the RA and DE charts to use the same Y-axis range, based on the larger error of the two. This makes it easier to compare RA and DE at a glance.

## Advanced Sequencer Integration

The following triggers and sequence items allow MLPT to be fully automated within the Advanced Sequencer.

All MLPT triggers and sequence items include a **Re-center** toggle. When enabled, the system automatically performs a plate-solve and recenter after a new MLPT model has been successfully generated. This ensures your target remains perfectly positioned following the adjustment.

### MLPT Automation Triggers

#### MLPT After Flip
![alt text](image-10.png)
This trigger initiates the creation and execution of a new MLPT model immediately following a meridian flip. This ensures pointing accuracy is maintained on the new side of the pier.

NINA 3.2 and above: The plugin integrates directly with NINA's internal event system, automatically triggering upon a successful flip.

Legacy NINA versions (Pre-3.2): The plugin employs a manual detection method to identify a flip event and activate the process.

#### MLPT If Exceeds
![alt text](image-11.png)
This trigger performs a proactive check before each exposure to ensure data integrity. It reads the "Remaining MLPT Time" value from Autoslew. If the duration of the next planned exposure is longer than this remaining time, the trigger will automatically start a new MLPT. This prevents a situation where the guiding model expires mid-exposure, which could compromise image quality.

#### MLPT After Time
![alt text](image-12.png)
As the name implies, this trigger will regenerate the MLPT tracking model after a user-defined time interval has elapsed. This is used to periodically refresh the model to account for gradual changes in the mount's alignment or atmospheric conditions.

> For most use cases, the "If Exceeds" trigger provides the most efficient and robust automation, making the "After Time" trigger redundant. The "If Exceeds" trigger intelligently initiates a new MLPT only when needed, based on the model's remaining validity.
> The "After Time" trigger is retained for legacy compatibility and for specific scenarios where a user may require a forced model recalibration at a fixed interval, regardless of the model's current status.


### MLPT Sequence Items

#### MLPT Start
![alt text](image-13.png)
This instruction initiates the Model Local Pointing Test (MLPT) process. It should be executed immediately before your first imaging exposure to ensure the highest possible tracking accuracy from the start of your data acquisition.

> - The "MLPT Start" instruction must be placed inside a Target Container. This is essential for the plugin to correctly inherit the target's celestial coordinates.
> - The mount must already be slewed and settled on the intended target before the sequence reaches this instruction.

#### MLPT Stop
![alt text](image-14.png)
This instruction provides a method to manually terminate the MLPT process before the end of a sequence. It is useful for advanced sequencing or troubleshooting.

> Autoslew does not automatically disable MLPT when the mount slews to a new target. Using this instruction ensures the MLPT process is cleanly stopped when it is no longer required for the current target or conditions.

---

# Advanced Sequence Example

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
|                           | MLPT Start               | Set duration and RA interval  |
|                           | Take images (...)        | Define exposure time, binning, filters, etc|
| **Sequence End Area**     | Fans Off                 | Turn off cooling system                    |
|                           | Covers Close             | Close telescope covers      |
|                           | Motor Off                | Power down mount                           |


  
![alt text](image.png)

### Target Scheduler

For Target Scheduler, drag your MLPT triggers into the parent container (same as e.g. AF after time).

To start MLPT, drag your **MLPT Start** sequence item into the TS custom event container "Before New Target Instructions".

---

# Enhanced Plugin Tools

## Motor Power
![alt text](image-2.png)
A dedicated instruction to power the ASA mount motors on or off. This can be used to conserve power when the mount is not in active use or as part of a safe shutdown procedure.

## Fan Speed Control
![alt text](image-3.png)
A dedicated instruction to manage the cooling fan speed.
Sets the fan to a specific speed level, typically from 1 (lowest) to 9 (highest).

> This command is only functional when the fans are connected to and managed directly by Autoslew. It does not work if the fans are controlled via ASA ACC.

## Covers Control
![alt text](image-4.png)

Dedicated instructions to open or close the ASA telescope covers.

Provides automated control to open covers at the start of a session and close them upon completion or in response to weather triggers.

> This command is only functional when the covers are connected to and managed directly by Autoslew. It does not work if the covers are controlled via ASA ACC.

## Weather Data Update for Refraction Calculation
![alt text](image-5.png)
![alt text](image-7.png)

To ensure the highest pointing and tracking accuracy, Autoslew requires current atmospheric data to calculate refraction. You can automate this process within the plugin.
* Instruction: Weather Update

* Trigger: Weather Update After XX min

> The weather data should *NOT* be updated during an imaging session. The mount *WILL* move when sending new refraction data. Best practice is to send new data only before each imaging session.

## Rotator Limit Avoidance Trigger
![alt text](image-6.png)

This advanced trigger is essential for Alt-Az mount users where the rotator also acts as a field derotator. It proactively prevents the rotator from reaching its mechanical limits during a sequence.

* Function: The trigger continuously monitors the planned rotator position for the next exposure. If it detects that the rotator would hit its hardware limit, it automatically commands a 180° flip before the exposure begins. This ensures an uninterrupted imaging sequence without manual intervention.

* Applicability: Required only for Alt-Az mounts with an integrated derotator.

## Mount-Based Dithering Trigger
![alt text](image-8.png)

For users who guide with PHD2 but prefer to use the mount's native capabilities for dithering, this trigger provides a dedicated solution.

* Function: The "Mount Dither" trigger operates similarly to the standard "Dither After" trigger but exclusively uses the mount (via the ASCOM/Alpaca driver) to perform the dithering motion, bypassing PHD2 for this specific task.

> Note: The settling parameters for pulse guiding (which occur after the dither) are not configured in this plugin. These thresholds, namely PulseGuide Tolerance and Maximum Wait Time, are defined within the Autoslew application itself.
![alt text](image-1.png)

## ASA Mount Error Monitor Trigger
![alt text](image-9.png)
This trigger provides continuous monitoring for ASA mounts, specifically watching for motor-related fault conditions.

Its purpose is to serve as a condition within a DIY Trigger block. When a motor error is detected, the trigger activates, allowing you to define a fully customized response.

---

# Important Operational Notes

## Automated Dome Control
To ensure a safe and successful operation, this plugin automatically manages your dome settings during the (MLPT) and pointing model building processes.

The plugin will temporarily disable specific dome-related functions in NINA and will restore them to their original state upon completion.

Please do not manually adjust dome settings or synchronization while these processes are active. Interfering may cause conflicts, interruptions, or incorrect model data.

You maintain full control over the procedure. You can safely terminate the MLPT or pointing model run at any time by clicking the Stop button, available in both the interactive and advanced sequencer interfaces.

You can configure this behavior in the plugin options. Enable the "Use native NINA dome control" setting if you prefer NINA to manage the dome during these operations instead of the plugin's internal logic.

[![Demo Video](https://img.youtube.com/vi/mxii6FCW5C8/0.jpg)](https://www.youtube.com/watch?v=mxii6FCW5C8)