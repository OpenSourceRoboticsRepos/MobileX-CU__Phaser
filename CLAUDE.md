# CLAUDE.md

## What this is

Phaser (Carver, Schwartz et al., "Set Phasers to Stun: Beaming Power and Control to Mobile Robots with Laser Light",
IROS 2025, arXiv 2504.17865): a stereo camera pair finds a robot, a voice-coil mirror steers a 915 nm laser beam onto it
for power delivery, and the laser current is FSK-modulated (12.5 Hz / 25 Hz / DC) to send left / right / forward.
The system is hardware; the repository holds the calibration and steering software with example data.

## Layout

- `track_steer/` - Python: `stereo_calibration.py` (checkerboard, OpenCV), `im_proc.py` (blob detection),
  `localization.py` (DLT triangulation), `geometry.py` (surface fits, tangent planes), `laser_calibration.py`
  (laser pose from X/Y scans at several depths; map from laser angles to mirror commands), `deploy.py` (tracking and
  steering loop), `cam_data_collection.py` (recording), `lib/` (Optotune mirror over serial, Allied Vision cameras).
  Notebooks `laser_pose_recovery.ipynb` and `mapping.ipynb` with stored outputs.
- `track_steer/*_input/example/` - example images (50 checkerboard pairs, 649 pose-scan pairs, 590 spiral pairs, 2.6 GB)
  and the 2D laser points; `track_steer/params/` - example camera and laser parameters (mm, camera 1 frame).
- `laser_modulation/` - Rohde & Schwarz HMP4040 control. `millimobile/` - nRF5340 firmware (Zephyr / nRF Connect SDK);
  the FSK decoder is `update_comms()` in `src/main.c`.

## Run (upstream)

Conda environment `track_steer/phaser_env.yml` (macOS build strings; lacks sympy, pandas, pyserial, jupyter, ipympl), then the
notebooks (they open OpenCV windows and wait for a key per image). `deploy.py` needs the cameras, the mirror and VimbaX.

## Docker (replication)

- `Dockerfile`: python:3.8-slim with the versions of `phaser_env.yml`; CPU only. The repository is mounted at `/repo`.
- `docker/run_demo.py`: runs the authors' unmodified functions headless, stage by stage, and compares with the notebooks'
  stored outputs, the shipped parameters and the paper. `docker/hw_standins.py`: replayed cameras and a recording serial
  port for `deploy.py`. `docker/fsk/fsk_host.c`: host test of `update_comms()` on a synthetic signal.
- Stages, criteria and options: `docker/README_docker.md`.

## Notes

- `example_stereo_params.pkl` was pickled from `__main__`: import the classes of `stereo_calibration.py` there first.
- `visualize_poses()` changes the sign of `stereo_cam_params.T[:2]` in place; reload the parameters afterwards.
- "Mirror x/y RMS" printed by `mapping.ipynb` is the RMS of (phi - fitted command), see `geometry.py:197`.
