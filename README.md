# Optical Model Validation

## TODO:
- project motivation in overview
- Fix FOV/EFL table to include averages across the board
- Add images
    - "ensure graph looks like this"
    - experiment setup
    - 

<details>
<summary>Table of Contents</summary>

- [Overview](#overview)
  - [Supported Measurements](#supported-measurements)
  - [Imaging Targets](#imaging-targets)
  - [Data Entry](#data-entry)
- [Repository Structure](#repository-structure)
- [Preparation](#preparation)
  - [Required Equipment](#required-equipment)
  - [Software Setup](#software-setup)
  - [General Setup](#general-setup)
- [Test Procedures](#test-procedures)
  - [Best Focus](#best-focus)
  - [Field of View and Effective Focal Length](#field-of-view-and-effective-focal-length)
  - [Modulation Transfer Function (MTF)](#modulation-transfer-function-mtf)

</details>

## Overview
This repository contains the tools and instructions needed to experimentally validate the accuracy of a digital optical model against its corresponding physical counterpart.
The objective is to create a repeatable procedure for conducting a preliminary comparison of an optical system's simulated and experimental performance. The results can then be used to assess the simulation’s credibility for subsequent optical analysis. 

> **Note:** This repository specifically provides details to navigate Ansys Zemax OpticStudio. However, other simulation softwares with the required analysis tools will suffice as well. 


### Supported Measurements
- Finding the optimal thread position for best focus
- Calculating the system's field of view and effective focal length
- Modulation Transfer Functions across different field positions

### Imaging Targets
- 2500 x 2500 px Siemens star target
- 10 x 10 checkerboard pattern
- 2500 x 2500 px slanted edge target with 5&deg; edge angle 

<img src="figures/targets.png" alt="Imaging targets" width="350">

Respective scripts for generating each target are included. Target dimensions and other image parameters can be easily modified.

### Data Entry
- [Google Sheets template](https://docs.google.com/spreadsheets/d/19bQ3YoSR_WSW7G-d8i1SoJNDLfoneezhGHcqGAoD-7E/edit?usp=sharing) for recording experimental results

## Repository Structure

```text
optical_model_validation/
    ├── target_scripts/        # Printable target-generating scripts
    │   ├── siemens.py
    │   ├── checkerboard.py
    │   └── slanted_edge.py
    ├── targets/               # Image folder of targets
    │   ├── siemens.png
    │   ├── checkerboard.png
    │   └── slanted_edge.png
    ├── test_images/           # Empty test image storage folder
    ├── analysis_scripts/      # Image analysis scripts
    │   ├── best_focus.py
    │   ├── fov_efl.py
    │   └── mtf_fp.py
    ├── figures/               # Figures displayed in the README
    ├── requirements.txt       # Required Python packages
    └── README.md              # Project documentation

```

## Preparation

### Required Equipment
- Optical system for test
- Optics simulation file for comparison
- Camera sensor datasheet
- A stable, movable test bench
- Printed imaging targets
- Digital calipers with at least a 0.01 mm resolution
- Measuring tape

### Software Setup

Install [Python](https://www.python.org/downloads/) and [Git](https://git-scm.com/downloads) before continuing.

Open a terminal and run the following commands:

1. Clone the repository and enter the project folder

   ```bash
   git clone <https://github.com/yzrshen/optical_model_validation.git>
   cd optical_model_validation
   ```
2. Install required packages

    ```bash
    pip install -r requirements.txt
    ```

3. Create an empty folder named `test_images` inside the project:

   ```bash
   mkdir test_images
   ```
   
### Zemax Setup

Install [Ansys Zemax OpticStudio](https://ansys.synopsys.com/en-gb//academic/students/ansys-student)

### General Setup

1. Print targets on matte-white paper/cardstock with the highest print quality setting available. Disable any options such as "fit to page" that changes the target dimensions 

2. Secure camera to test bench

3. Align targets onto a vertical surface, perpendicular to the camera's optical axis

4. Ensure the targets are flat and evenly illuminated. Try to eliminate glare, shadows, and reflections 

5. Disable automatic image adjustments where possible

6. Record results in provided datasheet

## Test Procedures

### Best Focus

1. Prepare Siemens star target
2. Align the center of the target with the camera's optical axis
3. Determine an object distance where the target covers a majority of the image. Measure and record parallel to the optical axis the distance between target plane and front face of the lens housing
4. Establish an expected best-focus position. Offset the thread by 0.80mm from the expected best-focus position
5. Measure and record the total length of the camera system, from the sensor to the front face of the lens housing
6. Capture an image of the target. Save the image to ``test_images/`` and rename to represent the length of the system
7. Using calipers, adjust the thread by an increment of 0.10mm towards the direction of the expected best-focus position
7. Perform a "coarse sweep". Repeat steps 6-7 until 15 images are captured. Ensure each increment is constant for this step
8. Run the ``best_focus.py`` analysis script using images taken in the last sweep
9. Determine a new expected best focus position near the peak of the "Image sharpness vs. thread position" graph
10. Offset the thread by 0.25mm from the new expected best-focus position.
11. Perform a "fine sweep". Repeat step 6-7 for 15 more images, this time with a thread position increment of 0.03mm instead.
12. Run ``best_focus.py`` using images taken in the last sweep
13. Interpret best focus position from the peak of the graph
14. Record system length and corresponding laplacian value terminal outputs

> **Zemax comparison:** 
>
> 1. Go to ``Optimize > Quick Adjust``
> 2. Under ``Adjust Surface``, select the surface corresponding to the focus thread and ``Thickness``
> 3. Set ``Criterion`` to ``Spot Size Radial`` and ``Evaluate Surface`` to ``Image``
> 4. Go to ``Setup > Lens Data``. Sum the thickness for every surface in the camera
> 5. Compare simulated and experimental camera lengths 

### Field of View and Effective Focal Length

1. Prepare checkerboard target and general setup
2. Using calipers, measure the size of each square in milimeters
3. Position setup so that target takes up roughly 50% - 80% of the frame
4. Align the center of the target with the camera's optical axis
5. Focus camera lens
5. Measure and record the distance parallel to the optical axis between target plane and front face of the lens housing. 
6. Capture at least 3 images without adjusting the setup. Save images to ``test_images/``
7. Run ``fov_efl.py`` analysis script with only images taken from the same object distance
8. Perform steps 3-8 twice more. Slightly adjust object distance for each trial
9. From the terminal's outputs, record the mean EFL, horizontal half-field, and vertical half-field for all 3 trials

> **Zemax comparison:** 
>
> 1. Go to ``Analyze > Reports > Prescription Data``
> 2. Find and record Effective Focal Length value. Compare with averaged "mean EFL" value from the experiment
> 3. In System Explorer, go to ``Fields > Open Field Data Editor``. Set ``Type`` to ``Real Image Height``
> 4. Define a field position named "Horizontal Edge". Set ``X (mm)`` as half of the sensor width and ``Y (mm)`` as 0
> 5. Define a field position named "Vertical Edge". Set ``X (mm)`` as 0 and ``Y (mm)`` as half of the sensor height
> 6. Once edge positions are defined by real image height, set ``Convert To`` to ``Angle``
> 7. Record X and Y field angles. Compare field angles to the averaged "horizontal half-field" and "vertical half-field" values from the experiment

### Modulation Transfer Function (MTF)

1. Prepare slanted edge target
2. In line 1-3 of ``mtf_fp.py``, change ``pixel_pitch_um``, ``sensor_width_px`` and ``sensor_height_px`` to match sensor specifications
3. Position setup so that the target takes up 10-20% of the image width
4. Measure and record parallel to the optical axis the distance between target plane and front face of the lens housing
5. Run the **Best Focus** test procedure to find the thread position that produces the sharpest image for this object distance. Lock the focus mechanism in place
6. Align center region of the slanted edge with the optical axis as closely as possible
7. Capture an image. Record the terminal's field position output
8. Without changing the setup, reposition the target's center to best match the following positions:

    - Center
    - Mid-field horizontal
    - Mid-field vertical
    - Mid-field diagonal
    - Corner

   Image and record the field data for each position. Ensure the entire green border remains visible at each position.
9. Individually load images into ``mtf_fp.py``. In the text box ``Requested MTF``, input 0.1, 0.3, and 0.5. Record spacial frequency outputs from the terminal


> **Zemax comparison:** 
>
> 1. In System Explorer, go to ``Fields > Open Field Data Editor``, set ``Type: Real Image Height`` and ``Normalization: Radial``. 
> 2. Enter field positions determined from the experimental measurements
> 3. Go to ``Analyze > MTF > FFT MTF``
> 4. In the settings tab, select a field position for comparison
> 4. Select ``Text`` option in the bottom left. Find the MTF values closest to 0.10, 0.30, and 0.50
> 6. Record spatial frequencies for each respective MTF value
> 7. Repeat steps 4-6 for each field position
> 8. Compare simulation and experimental spacial frequencies for all 3 MTF values at each field position
