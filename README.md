**Interactive Bézier Rope Simulation**
Assignment Submission – Graphics & Motion Interaction

**Overview**
This project implements an interactive cubic Bézier curve that behaves like a springy rope responding to real-time user input.
The rope is visualized using manual Bézier math, explicit tangent computation, and a custom spring–damping physics model.
No animation, physics, or Bézier libraries were used. All math and motion logic are implemented from first principles.

**Objective**
The goal of this assignment is to demonstrate understanding of cubic Bézier curves, tangent computation,
real-time physics-based motion, and smooth interactive rendering at 60 FPS.

**Conceptual Model**
The rope is represented as a cubic Bézier curve defined by four control points:
P0 – fixed left endpoint
P3 – fixed right endpoint
P1 & P2 – dynamic control points that deform the curve

**Bézier Curve Mathematics**
B(t) = (1 − t)³P0 + 3(1 − t)²tP1 + 3(1 − t)t²P2 + t³P3

**Tangent Vector Computation**
B′(t) = 3(1 − t)²(P1 − P0) + 6(1 − t)t(P2 − P1) + 3t²(P3 − P2)

**Physics Model**
Acceleration = −k(position − target) − damping × velocity
Velocity and position are updated using Euler integration.

**Interaction Design**
Mouse movement disturbs the rope.
Dynamic control points follow the cursor with spring-based smoothing.
Endpoints remain fixed.

**Visual Design**
Layered strokes, subtle glow, smooth curves, and on-canvas instructional text are used for clarity and aesthetics.

**Performance**
Uses requestAnimationFrame for smooth rendering.
Maintains ~60 FPS on standard hardware.

*Technologies Used*
HTML5 Canvas
Vanilla JavaScript

**How to Run**
Open index.html in any modern browser.
Click and move the mouse to interact.

**iOS Adaptation**
Web mouse input maps to CoreMotion gyroscope input.
Rendering logic translates to Core Graphics or CAShapeLayer.

Summary
This project demonstrates strong fundamentals in math-driven graphics, physics simulation, and interactive rendering.
