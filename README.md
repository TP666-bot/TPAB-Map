# TPAB-Map

## Real-time dense spatial intelligence for RGB-D systems

TPAB-Map is a research-oriented RGB-D mapping platform for reliable online
scene understanding, visual-inertial motion estimation, and dense spatial
reconstruction. It is designed for embedded robotics platforms and supports
live acquisition from Intel RealSense D435i sensors.

### Research focus

- Real-time RGB-D odometry with robust feature tracking
- Incremental graph-based spatial estimation
- Dense depth-driven 3D reconstruction and occupancy mapping
- Persistent map databases for repeatable experiments
- ROS 2 integration for reproducible robotic workflows
- Desktop visualization through TPAB-Map Viz and RViz2

### D435i demonstration

The validated embedded workflow runs on Ubuntu 22.04 with ROS 2 Humble and
publishes synchronized color and aligned-depth streams at camera rate. The
mapping pipeline produces live odometry, map graph updates, and a persistent
dense reconstruction database.

```bash
cd ~/rtabmap_d435i_ws
./start_mapping.sh --new --demo
```

Move the camera slowly through a textured environment. The visualization
windows show the estimated trajectory and progressively reconstructed scene.

### Verification

```bash
cd ~/rtabmap_d435i_ws
./verify_mapping.sh
tail -f latest_mapping_log
```

### Project status

TPAB-Map is an actively configured research platform. Benchmark reports,
dataset protocols, parameter profiles, and hardware-specific reproducibility
notes will be added as the experimental pipeline evolves.

## License and attribution

This repository contains a research software snapshot and integration layer.
See the source tree for the applicable component licenses and attribution
notices. Experimental modifications are maintained under the TPAB-Map project.
