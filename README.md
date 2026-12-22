# SO101 Learning

![SO101 robot arm in MuJoCo](assets/theme.png)

Learning robot motion planning from first principles with the SO101 arm, Python, and MuJoCo. This project builds the mathematical and geometric foundations needed to understand robot motion before working with hardware or AI.

## Learning approach

Each notebook explores one concept through geometric intuition, mathematical derivations, worked examples, explicit implementations, visualizations, and exercises. Core calculations are written from scratch, then checked against known results or MuJoCo where appropriate.

Every lesson includes a deeper, code-free theory companion in **DOCX and PDF**, with notation, proofs, diagrams, and worked solutions. All learning materials are written in English.

## Lessons

Follow these notebooks in order:

1. [Angles and Circular Motion](notebooks/angles-and-circular-motion.ipynb) — radians, circular geometry, and angle conventions.
2. [Coordinate Frames in 2D](notebooks/coordinate-frames-in-2d.ipynb) — express the same geometry in different reference frames.
3. [Chaining Coordinate Transformations](notebooks/chaining-coordinate-transformations.ipynb) — compose frame relationships and understand operation order.
4. [Rotations in 3D](notebooks/rotations-in-3d.ipynb) — rotation matrices, basis directions, and spatial rotation order.
5. [Rotation About an Arbitrary Axis](notebooks/rotation-about-an-arbitrary-axis.ipynb) — derive and implement Rodrigues' formula.
6. [Unit Quaternions](notebooks/unit-quaternions.ipynb) — quaternion algebra, half-angle encoding, composition, and SO101 reference orientations.

The current lessons focus on motion foundations. Rigid transformations, robot forward kinematics, inverse kinematics, and motion-planning algorithms are later topics.

The SO101 model connects these concepts to a concrete robot: interpreting its reference frames, understanding joint rotation axes, and building toward tool-pose calculations and motion planning. The focus is understanding why the mathematics works and implementing it step by step.
