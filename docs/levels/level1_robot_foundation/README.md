# Level 1 - Robot Foundation and Simulation

**Target duration:** ~7 days
**Packages involved:** `terrabot_description`, `terrabot_gazebo`, `terrabot_control` (plus `terrabot_interfaces` only if you need it; you probably don't yet)

## 🎯 Objective

By the end of Level 1 you will have a **differential-drive rover simulated in Gazebo, inside a terrace garden world, that you can drive around with the keyboard**, with correct sensor data, odometry and TF, all started from a single launch command.

This level is the foundation for everything else. Navigation (Level 2) needs good odometry, a lidar and a clean TF tree. The arm (Level 3) will be attached to the model you build here. A sloppy Level 1 will cost you time in every later level, so favour correctness over speed.

## 🧭 How to Use This Guide

- Work through the stages **in order**. Each stage ends with a **checkpoint**; don't move on until you can pass it.
- Each stage lists **concepts to understand** first, then **tasks**, then **self-check questions**. If you can't answer the questions in your own words, revisit the concepts.
- This guide deliberately contains **no code**. Use the official documentation, the example packages shipped with ROS 2 and Gazebo, and your own experiments. Reading other people's working examples is fine; copying them without understanding them is what this guide is trying to prevent.
- Keep a short **learning log** (in `docs/reports/`) of problems you hit and how you solved them. It's useful for later levels and for your final write-up.
- Commit at the end of every stage with a meaningful message.

> **Version note:** your stack is Ubuntu 26.04 + ROS 2 Lyrical + the Gazebo release paired with it. Package names and some launch details change between ROS/Gazebo releases, so always check the documentation for **your** release rather than older tutorials. Verify any package name you find in a tutorial actually exists for Lyrical before building a plan around it.

## 🗓️ Suggested Time Plan

| Day | Stages |
|---|---|
| 1 | 0 Environment, 1 ROS 2 fundamentals |
| 2 | 2 Workspace and package setup, 3 Design the robot on paper |
| 3 | 4 Robot model (URDF/Xacro) and RViz visualisation |
| 4 | 5 Garden world, 6 Spawn the robot |
| 5 | 7 Sensors and ROS-Gazebo bridge |
| 6 | 8 ros2_control, 9 Teleoperation and odometry |
| 7 | 10 Launch consolidation, 11 Validation, documentation, wrap-up |

Treat this as a guide. Stage 4 and Stage 8 are where most people lose time.

---

## Stage 0 - Environment Setup and Verification

**Goal:** a working, verified ROS 2 + Gazebo installation before you write anything.

**Concepts to understand**
- What ROS 2 distributions are, and why the distro name matters for package names.
- What "sourcing" a setup file does to your shell environment.
- What `rosdep` is for and how it relates to `package.xml`.
- The difference between ROS 2 and Gazebo, and what a "bridge" between them does.

**Tasks**
- Confirm ROS 2 Lyrical is installed and sourced in a new terminal.
- Install the Gazebo simulator version supported by Lyrical, and the ROS-Gazebo integration packages (bridge, `ros2_control` integration, sim launch helpers).
- Install `ros2_control`, `ros2_controllers`, `xacro`, `robot_state_publisher`, `joint_state_publisher_gui`, RViz2, and a keyboard teleop package.
- Make sure Gazebo can render on your setup. You are on WSL, so check GPU/GUI support (WSLg) and expect performance quirks.
- Run the stock demos: a ROS 2 talker/listener pair, and an empty Gazebo world.
- Write the install steps you actually used into `docs/setup/`.

**Self-check**
- Why does a new terminal not "see" ROS 2 until you source the setup file?
- Where does ROS 2 look for packages, and how would you check which packages it can currently find?

**✅ Checkpoint:** talker/listener works across two terminals, Gazebo opens and renders an empty world with acceptable frame rate, RViz2 opens.

---

## Stage 1 - ROS 2 Fundamentals

**Goal:** be comfortable with the vocabulary you'll use for the rest of the project.

**Concepts to understand**
- Nodes, topics, publishers/subscribers, services, actions, parameters.
- Message types: `geometry_msgs/Twist`, `nav_msgs/Odometry`, `sensor_msgs/LaserScan`, `sensor_msgs/Imu`, `sensor_msgs/JointState`.
- The ROS 2 command line tools for introspection (`ros2 node`, `topic`, `param`, `interface`, `doctor`).
- Launch files and why they exist.
- QoS basics: why a subscriber sometimes receives nothing even though a publisher exists.
- **TF2**: coordinate frames, parent/child relationships, static vs dynamic transforms, and why TF must form a tree.
- **Simulation time**: what `/clock` is and what `use_sim_time` does. This is the source of a huge share of beginner bugs.
- Standard conventions: REP-103 (units and axes) and REP-105 (`map`, `odom`, `base_link` frame naming).

**Tasks**
- Complete the official ROS 2 beginner CLI tools and client library tutorials.
- Run the turtlesim demo and drive it with keyboard teleop. Inspect which topic carries the velocity commands and what message type it uses; this is the same mechanism you'll use for TerraBot.
- Run the TF2 tutorials and use a tool to view a frame tree.

**Self-check**
- What's the difference between a topic and a service, and which would you use for velocity commands?
- What does it mean that `odom` is the parent of `base_link`? Who publishes that transform on a real robot?
- If two different nodes both publish a transform to the same child frame, what goes wrong?

**✅ Checkpoint:** you can explain the TF tree you saw in the tutorial and use the CLI tools to find out what's being published, by whom, and at what rate.

---

## Stage 2 - Workspace and Package Setup

**Goal:** turn the empty directory skeleton into packages that `colcon` can build.

**Concepts to understand**
- What makes a directory a ROS 2 package: `package.xml` and the build-type files.
- `ament_cmake` vs `ament_python`, and which package needs which:
  - Data-only packages (description, gazebo) are typically `ament_cmake` with installed resource folders.
  - Packages with Python nodes (control helpers) are typically `ament_python`.
- How `colcon build` produces `build/`, `install/`, `log/` and why you never edit `install/`.
- Why files such as `urdf/`, `launch/` and `config/` must be explicitly installed to be found at runtime.
- `--symlink-install` and what it changes for iteration speed.

**Tasks**
- Add the missing packaging files to `terrabot_description`, `terrabot_gazebo` and `terrabot_control` (the other packages can wait until their level).
- Declare dependencies correctly in each `package.xml`.
- Add a `.gitignore` that excludes build artefacts.
- Build the workspace and confirm each package is discoverable.

**Self-check**
- What is the difference between a *build* dependency, an *exec* dependency and a *test* dependency?
- You edit a launch file and the running system doesn't change. Give two possible reasons.

**✅ Checkpoint:** a clean `colcon build` succeeds, sourcing the workspace makes all three packages visible, and a file placed in a resource folder can be located at runtime through its package share directory.

---

## Stage 3 - Design the Robot on Paper

**Goal:** make every important decision once, before modelling, so the model and the controller config agree.

**Concepts to understand**
- Differential drive kinematics: how left/right wheel speeds produce linear and angular velocity.
- Wheel radius and wheel separation, and why the controller needs the exact same values as the model.
- Why a passive caster (or a similar third contact point) is needed for stability.
- Centre of mass, ground clearance, and how they affect tipping on a ramp or step.
- Which frames you'll need: at minimum `base_footprint`, `base_link`, wheel links, sensor links.

**Tasks**
- Decide on the rover's overall size, wheel size, wheel spacing and mass. Make it plausible for a terrace garden: narrow enough to pass between planters, small enough to be a hobby robot.
- Decide where the lidar, IMU and (later) the arm base will mount. **Reserve space on the top deck for the arm now**, even though you won't build it until Level 3.
- Draw a labelled top view and side view with dimensions. Define axis directions following REP-103 (x forward, y left, z up).
- Draw the planned **TF tree** and the planned **list of topics** (names and types) you expect the finished system to expose.
- Put the sketch and the numbers in `docs/architecture/`. These numbers become your single source of truth.

**Self-check**
- If the wheel separation in the controller is 10% larger than in the model, what will you observe when you command a rotation in place?
- Why would you place the base frame at the middle of the axle rather than the middle of the chassis?

**✅ Checkpoint:** a one-page design sheet with dimensions, mass, frames, TF tree and expected topics exists in `docs/architecture/`.

---

## Stage 4 - Robot Model (URDF/Xacro) and Visualisation

**Goal:** a correct, parameterised robot description that displays properly in RViz.

**Concepts to understand**
- URDF: links, joints, joint types (fixed, continuous, revolute), origins and axes.
- Visual vs collision geometry, and why collision geometry should be simpler.
- **Inertial properties**: mass, centre of mass, inertia tensor. Gazebo is unforgiving with bad inertias (robots jitter, explode or sink).
- Xacro: properties, macros, includes, arguments. Why you'd use a macro for the wheels.
- How `robot_state_publisher` turns a URDF plus joint states into TF.
- Why Xacro is split across files (base, wheels, sensors, Gazebo-specific tags, ros2_control section).

**Tasks**
- Build the rover model in Xacro with: base footprint/link, two driven wheel joints, a caster, and a lidar and IMU link. Use primitive shapes (box, cylinder, sphere) first. Meshes are optional polish, not a requirement.
- Put all dimensions in named properties so changing one number updates the whole model.
- Give every link realistic mass and inertia. Learn how to compute inertia for basic shapes rather than guessing.
- Add a mounting link or reserved frame for the future arm.
- Create a launch file in `terrabot_description` that loads the Xacro, runs `robot_state_publisher` and opens RViz with a saved config (store it in `rviz/`).
- Use the joint state GUI tool to spin the wheels and check the axes and directions.
- Check the URDF is valid with the URDF checking tools and inspect the resulting frame tree.

**Self-check**
- Which way does a wheel spin when you command a positive joint value, and does that match "forward = +x"?
- Why are wheels `continuous` joints and not `revolute`?
- What happens in RViz if your TF tree has two disconnected parts?

**✅ Checkpoint:** in RViz the robot appears with correct proportions, wheels rotate about the right axis, the TF tree is a single connected tree rooted at the base, and no links are missing mass/inertia.

---

## Stage 5 - Terrace Garden World

**Goal:** a simulated environment that looks and behaves like a small terrace garden and will still serve in Levels 2-5.

**Concepts to understand**
- SDF: world, model, link, collision, visual, static models.
- Gazebo world plugins (physics, user commands, scene broadcaster, sensors system) and why a world without them behaves strangely.
- Static vs dynamic models and why plants/pots should be static.
- Physics step size and real-time factor.
- Model and resource paths: how Gazebo finds your models.

**Tasks**
- Create a world with a flat floor, outer walls or railings defining the terrace boundary, and some obstacles/furniture.
- Create reusable plant-pot models (a pot plus a simple stylised plant). Place **at least 4 distinctly positioned plants**. Keep their coordinates written down in the design docs, since Level 2 will use them as waypoints.
- Leave enough clearance (corridor width) for the rover to pass, with a couple of tighter gaps to test later navigation.
- Make plants visually distinct (colour or size), since the camera in Level 3 will look at them.
- Configure resource paths so models are found without manual environment fiddling.
- Open the world in Gazebo without the robot and check physics stability and performance.

**Self-check**
- Why must the floor and walls be defined with collision geometry, not just visual?
- Your simulation runs at 0.3x real time. What could you adjust, and what are the trade-offs?

**✅ Checkpoint:** the world loads reliably from a launch file, runs at a reasonable real-time factor, and the plant coordinates are documented.

---

## Stage 6 - Spawn the Robot in Gazebo

**Goal:** your URDF appears in the world and stays stable.

**Concepts to understand**
- How a URDF is turned into an SDF model for Gazebo, and which URDF tags are Gazebo-specific.
- Spawning an entity from a topic/parameter containing the robot description.
- Friction coefficients (wheels vs ground vs caster) and their effect on motion.
- Spawn pose and why you spawn slightly above the ground.

**Tasks**
- Add the Gazebo-specific parts to the description (materials, friction, plugin hooks as needed).
- Write the launch file in `terrabot_gazebo` that starts the world, publishes the robot description, and spawns the rover at a defined start pose.
- Tune the caster and wheel friction until the robot sits still without drifting.

**Self-check**
- The robot spawns and slowly rotates or slides while idle. List three things you'd check.
- Why do you need `robot_state_publisher` running in the simulation, when Gazebo already knows the robot's pose?

**✅ Checkpoint:** the robot spawns on the garden floor, settles, and stays stationary indefinitely with no drift, jitter or sinking.

---

## Stage 7 - Sensors and the ROS-Gazebo Bridge

**Goal:** simulated sensor data and the clock are visible as ROS 2 topics.

**Concepts to understand**
- Gazebo transport topics vs ROS 2 topics, and how the bridge maps one to the other (including direction and message types).
- Gazebo sensor systems: lidar (2D range sensor), IMU, and their noise/update-rate/range settings.
- Sensor frames: the frame id in each message must match a link in your TF tree.
- Why `/clock` must be bridged and nodes configured to use simulation time.

**Tasks**
- Add a 2D lidar and an IMU to the robot, with realistic range, sample count, update rate and noise.
- Write a bridge configuration (store it in `terrabot_gazebo/config/`) for the clock, lidar scan, IMU and any other topics you need.
- Set `use_sim_time` consistently on every node that needs it.
- Visualise the laser scan in RViz against the robot model and confirm it lines up with the walls and plants in Gazebo.
- Check the scan and IMU publish at their configured rates.

**Self-check**
- The scan shows in RViz but is rotated 90° or offset. Where do you look?
- RViz shows "message filter dropping message: timestamp earlier than all data in the transform cache". What is happening?

**✅ Checkpoint:** `/clock`, scan and IMU topics exist with expected types and rates, and the scan visibly matches the simulated environment in RViz.

---

## Stage 8 - ros2_control Integration

**Goal:** drive the simulated wheels through `ros2_control`, the same architecture used on real robots.

**Concepts to understand**
- The `ros2_control` architecture: controller manager, hardware interface, resource manager, controllers, command and state interfaces.
- How the simulator acts as the "hardware" through a Gazebo-side `ros2_control` plugin.
- The `<ros2_control>` section of the URDF: which joints, which command interface (velocity) and which state interfaces (position, velocity).
- Controller types you need:
  - a joint state broadcaster, which publishes `/joint_states`;
  - a differential drive controller, which turns `cmd_vel` into wheel commands and publishes odometry and the `odom → base_link` transform.
- Controller lifecycle: unconfigured, inactive, active, and how controllers are loaded/spawned and activated.
- The controller parameter file: which parameters (wheel names, separation, radius, frame ids, velocity/acceleration limits, odometry options) must match your model.
- The `cmd_vel` message type used by the diff-drive controller in your release (stamped vs unstamped). **Check the documentation for your release**, since this has changed over time.

**Tasks**
- Add the `ros2_control` section to the Xacro for both driven wheel joints.
- Write the controller parameter YAML in `terrabot_control/config/`, taking the wheel radius and separation from your Stage 3 design sheet.
- Add the simulation plugin to the robot description and point it at your controller config.
- Write a launch file in `terrabot_control` that spawns the joint state broadcaster and the diff-drive controller after the robot is spawned.
- Check controller state with the `ros2_control` CLI tools and confirm both controllers are **active**.
- Remember the odometry TF is now published by the controller, so make sure nothing else is also publishing `odom → base_link`.

**Self-check**
- What is a command interface and what is a state interface? Give one example of each from this robot.
- The controllers fail to load. List the first three things you'd check in the logs.
- Why should the wheel radius appear in exactly one design document, even if it appears in two config files?

**✅ Checkpoint:** controllers show as active, `/joint_states` is publishing, and publishing a command on the velocity topic makes the wheels turn.

---

## Stage 9 - Teleoperation, Odometry and Behaviour Validation

**Goal:** prove the robot moves correctly and the odometry can be trusted.

**Concepts to understand**
- Odometry from wheel encoders: what it is, why it drifts, and why the simulator's version is nearly perfect compared with a real robot.
- Velocity limits and acceleration limits, and why smooth ramps matter for stability.
- Remapping topics so teleop and controller agree on names.

**Tasks**
- Drive the robot with a keyboard teleop node, remapped to the controller's command topic.
- Run a set of repeatable tests and record the results:
  - **Straight line:** command a known speed for a known time; compare the distance in Gazebo against odometry.
  - **Rotation in place:** command a full 360° turn; check the heading returns close to the start.
  - **Square path:** drive a square back to the start and measure the error.
  - **Obstacle contact:** drive gently into a wall and make sure it blocks the robot without the robot flipping or jittering.
  - **Stop command:** confirm the robot stops when the command stops (no runaway drift).
- Compare odometry vs. the true pose in Gazebo and note the error.
- Inspect the full TF tree while driving and confirm the transforms update smoothly.

**Self-check**
- Rotating in place gives 340° instead of 360°. What parameter is probably wrong?
- The robot drives in a gentle arc when you command a straight line. Give two candidate causes (model side and controller side).

**✅ Checkpoint:** you can drive the rover around the whole garden with the keyboard, and your recorded test results show odometry errors small enough for you to be comfortable relying on them for Level 2.

---

## Stage 10 - Launch Consolidation and Configuration Hygiene

**Goal:** one command starts everything, reproducibly.

**Concepts to understand**
- Composing launch files: including other launch files, passing arguments, conditional launching.
- Ordering and event handlers: why controllers must start only after the robot exists.
- Launch arguments for common switches (world name, spawn pose, headless mode, RViz on/off, use_sim_time).
- Where each type of configuration should live, so nothing is duplicated.

**Tasks**
- Create one top-level simulation launch file (in `terrabot_gazebo`) that starts the world, robot state publisher, spawn, bridge, controllers and optional RViz.
- Add launch arguments for at least: RViz on/off, headless on/off, and spawn pose.
- Audit for duplicated numbers (wheel radius, separation, frame names) and remove duplicates or document why they exist.
- Delete dead experiments and unused files.

**Self-check**
- You change the lidar mounting position in one file. How many other files need to change?
- Does the simulation start correctly if you run the launch command twice in a row without closing the first? What should happen?

**✅ Checkpoint:** from a freshly opened terminal, building and sourcing the workspace and then running one launch command brings up the complete simulation ready for teleoperation.

---

## Stage 11 - Validation, Documentation and Wrap-up

**Goal:** make the work reproducible and reviewable, then close the level.

**Tasks**
- Go through the **Acceptance Criteria** below line by line and record the result of each, with evidence (a screenshot, a TF tree image, a short note with the measured values) in `docs/reports/`.
- Add a README to each package you built, describing what it contains, how to launch it and what topics it provides.
- Update `docs/architecture/` with the final TF tree, final topic list and final dimensions.
- Update `docs/setup/` so a new machine could reproduce your environment.
- Record a short screen capture of teleoperating the robot through the garden (optional but valuable).
- Write down what went wrong and what you'd do differently, plus anything deferred to later levels.
- Update the **Project Status** in the root README.
- Commit and create a Git tag marking the end of Level 1.

---

## ✅ Acceptance Criteria

Check each item against your own work. Every item should be demonstrably true on a **clean build** (delete `build/`, `install/`, `log/` first).

### A. Build and Environment
- [ ] `colcon build` completes with no errors from a clean workspace.
- [ ] Build warnings are understood; none hide a real problem.
- [ ] Sourcing the workspace makes `terrabot_description`, `terrabot_gazebo` and `terrabot_control` discoverable.
- [ ] Build artefacts (`build/`, `install/`, `log/`) are not committed to Git.
- [ ] Setup steps for a fresh machine are documented in `docs/setup/`.

### B. Robot Model
- [ ] The robot is described in Xacro, with key dimensions defined once as named properties.
- [ ] The model has a base, two driven wheels, a passive support (caster or equivalent), a lidar link and an IMU link.
- [ ] Every link has a mass and a physically reasonable inertia.
- [ ] A space or frame is reserved for the Level 3 arm.
- [ ] The model displays correctly in RViz, and the TF tree is a single connected tree.
- [ ] Frame names follow REP-105 conventions and axes follow REP-103.
- [ ] Spinning each wheel joint in the joint state GUI rotates the correct wheel in the correct direction.

### C. Simulation World
- [ ] The garden world loads from a launch file without manual steps.
- [ ] It contains a bounded terrace area, at least 4 plant models in documented positions, and at least some obstacles.
- [ ] Plants and structures are static and stable (nothing falls over or drifts).
- [ ] Corridors are wide enough for the rover, with at least one tight gap.
- [ ] The simulation runs at a usable real-time factor on your machine.
- [ ] Plant coordinates are written down for use as Level 2 waypoints.

### D. Spawning and Physics
- [ ] The robot spawns at a configurable start pose.
- [ ] When idle, the robot stays still for at least 60 seconds with no drift, sinking or jitter.
- [ ] The robot does not flip or catch on the ground when accelerating, braking or turning at normal speeds.

### E. Sensors and Bridge
- [ ] `/clock` is bridged and all relevant nodes use simulation time.
- [ ] The lidar publishes laser scans at its configured rate, with the correct frame id.
- [ ] The IMU publishes at its configured rate, with the correct frame id.
- [ ] In RViz the laser scan lines up with the walls and obstacles in Gazebo.
- [ ] The bridge configuration lives in a file under `terrabot_gazebo/config/`, not hard-coded in a launch file.

### F. Control and Odometry
- [ ] A joint state broadcaster and a differential drive controller are both in the **active** state.
- [ ] Wheel radius and separation in the controller config match the model and the design sheet.
- [ ] `/joint_states` publishes continuously.
- [ ] Odometry is published, and the `odom → base_link` transform is published by exactly one source.
- [ ] Velocity (and, if used, acceleration) limits are configured and respected.
- [ ] Commanding a velocity makes the robot move in the expected direction; stopping the command stops the robot.

### G. Teleoperation and Validation Tests
- [ ] The robot can be driven around the entire garden using keyboard teleop.
- [ ] Straight-line test recorded (commanded vs. actual distance, odometry vs. Gazebo pose).
- [ ] Rotate-in-place test recorded (360° returns to the starting heading within a tolerance you chose and documented).
- [ ] Square-path test recorded with measured closing error.
- [ ] Collision with a wall does not cause instability.
- [ ] Test results with evidence are stored in `docs/reports/`.

### H. Launch and Reproducibility
- [ ] A single launch command starts the world, robot, bridge, controllers and (optionally) RViz.
- [ ] Launch arguments exist for RViz on/off, headless mode and spawn pose.
- [ ] Starting from a fresh terminal (build, source, launch, teleop) works without extra manual commands.
- [ ] Shutting down with Ctrl+C leaves no orphaned Gazebo or ROS processes.

### I. Documentation and Repository Hygiene
- [ ] Each package built in this level has a README describing its purpose, launch commands and interfaces.
- [ ] `docs/architecture/` contains the final dimensions, TF tree and topic list.
- [ ] No duplicated "magic numbers" or stale experiment files remain.
- [ ] Work is committed with meaningful commit messages and the end of Level 1 is tagged.
- [ ] The root README's Project Status is updated.

### J. Understanding (self-assessment)
You should be able to explain, without notes:
- [ ] The TF tree of your robot and who publishes each transform.
- [ ] The path a `cmd_vel` message takes until the wheels turn in Gazebo.
- [ ] The path a lidar measurement takes from Gazebo to RViz.
- [ ] Why `use_sim_time` matters and what breaks when it's wrong.
- [ ] How the wheel radius and separation affect odometry.

**Level 1 is complete when every item above is checked.** Items you consciously defer must be written down with a reason, not silently skipped.

---

## 🧰 Common Pitfalls

| Symptom | Likely area to investigate |
|---|---|
| Robot explodes, jitters or sinks on spawn | Inertia values, collision geometry overlap, spawn height |
| Robot slowly rotates or drifts when idle | Caster friction, asymmetric inertia, wheel friction mismatch |
| Rotation angle is wrong, paths are arcs | Wheel separation/radius mismatch between model and controller; wheel joint axes |
| Controllers never become active | Joint names in YAML vs URDF, missing simulation plugin, start order |
| RViz shows nothing or TF errors | `use_sim_time` mismatch, missing `/clock` bridge, wrong fixed frame, disconnected TF tree |
| Two conflicting `odom` transforms | Another node (or the Gazebo plugin) also publishing `odom → base_link` |
| Topics exist in Gazebo but not in ROS | Bridge config missing that topic or wrong message type/direction |
| Robot ignores `cmd_vel` | Wrong topic name, stamped vs unstamped message type, controller not active |
| Changes to files have no effect | File not installed by the package build, stale `install/`, forgot to rebuild/re-source |
| Poor simulation performance | World complexity, lidar sample count, physics step size, GPU passthrough on WSL |

## 📚 Where to Look

- ROS 2 official documentation for **your distro** (tutorials: CLI tools, client libraries, tf2, launch, URDF).
- `ros2_control` and `ros2_controllers` documentation (especially the differential drive controller page).
- Gazebo documentation (SDF specification, sensors, ROS integration/bridge guides).
- REP-103 and REP-105 for coordinate conventions and frame naming.
- Example packages: the Gazebo ROS integration demos and the `ros2_control` demo repository. Use them as references to study, not templates to paste.

## 🚫 Out of Scope for Level 1

Do **not** start these yet. They belong to later levels:

- SLAM, map building, localisation, Nav2 (Level 2)
- The robotic arm, its controllers and the camera (Level 3)
- Image processing and plant health analysis (Level 4)
- Notifications and mission management (Levels 4-5)

## ➡️ Hand-off to Level 2

When Level 1 is done, Level 2 expects from you:
- A stable robot with trustworthy odometry and a clean TF tree.
- A lidar publishing scans in the correct frame.
- A garden world with documented plant coordinates.
- A single launch command to start the simulation.
