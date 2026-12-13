# MATLAB projects

Control and simulation work I do in MATLAB. So far there is one project.

## PID control of DC motor speed

I modelled a DC motor as a transfer function from armature voltage to speed
and closed a PID loop around it. The script compares an initial set of gains
with a tuned set on a 1 rad/s step and prints the results. It's a simulation
only, and the motor values are assumed, not measured from a real motor.

![Step response of the open-loop motor, the initial PID and the tuned PID](docs/step_response.png)

*Fig. 1: Step response of the open-loop motor, the initial PID and the tuned PID.*

### Model

Speed over voltage for a DC motor:

`w(s)/V(s) = K / ((J*s + b)(L*s + R) + K^2)`

| Parameter | Symbol | Value |
|-----------|--------|-------|
| Armature resistance | R | 2 Ω |
| Armature inductance | L | 0.5 H |
| Motor constant | K | 0.05 V·s/rad |
| Rotor inertia | J | 0.02 kg·m² |
| Viscous friction | b | 0.001 N·m·s/rad |

The controller is a PID (`Kp + Ki/s + Kd*s`) with unity feedback.

| Gains | Kp | Ki | Kd |
|---|---|---|---|
| Initial | 10 | 20 | 0.5 |
| Tuned | 30 | 50 | 1.2 |

### Results

From the script's output, for a 1 rad/s step:

| Metric | Initial PID | Tuned PID |
|--------|-------------|-----------|
| Rise time | 0.179 s | 0.097 s |
| Settling time (2%) | 1.716 s | 0.931 s |
| Overshoot | 44.25 % | 38.22 % |
| Steady-state error | 0.0000 | 0.0000 |

The tuned gains settle almost twice as fast with a bit less overshoot. The
integral term removes the steady-state error in both cases. 38 % overshoot is
still a lot, so that's the next thing to work on.

The open-loop motor has a slow pole at s = -0.114 and takes about 34 s to
settle. On the plot it's scaled to a DC gain of 1 so all the curves share the
same 1 rad/s target. Unscaled, it settles at about 11 rad/s per volt.

### Running it

Needs MATLAB with the Control System Toolbox (`tf`, `pid`, `feedback`,
`step`, `stepinfo`).

```matlab
run('PID_Control_of_DC_Motor_Speed.m')
```

It prints the transfer function and the metrics table, and opens the plot
above.

### Next steps (not built yet)

- Lower the overshoot, with `pidtune` or a smaller Ki
- Add a load torque disturbance and compare how each set of gains rejects it
- Limit the voltage like a real driver would and add anti-windup

## License

MIT, see [LICENSE](LICENSE).
