# 2-DOF Robot Arm Logo Tracing

This project simulates a two-joint planar robot arm tracing a geometric crest and diamond path. The notebook calculates the arm's joint positions, uses inverse kinematics to follow the generated waypoints, and animates the traced path.

## Requirements

- Python
- NumPy
- Matplotlib
- FFmpeg, if you want to save the animation as an MP4

Install the Python packages with:

```bash
python -m pip install numpy matplotlib
```

## Run

Open `file.ipynb` in Jupyter Notebook or Visual Studio Code and run its code cell. The animation is displayed with Matplotlib and saved as `2dof_logo_trace.mp4` in the current working directory.

The notebook uses Matplotlib's FFmpeg writer to export the video. Install FFmpeg and make sure it is available on your system's `PATH` before running the cell. Without FFmpeg, the animation export will fail.

## How it works

- `Arm2DOF` implements forward and inverse kinematics for a planar arm.
- The waypoint generator builds a crest outline and an inner diamond from line segments.
- A proportional controller updates the joint angles to move the end effector toward each waypoint.
- Matplotlib animates the arm and its traced path.
