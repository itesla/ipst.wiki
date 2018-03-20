# Goal of the load-flow validation

The load-flow validation aims at ensuring the consistency of load-flow results with respect to a set of rules that describes what is a "correct" load-flow result. On the most abstract level, a load-flow result is "correct" if it describes a feasible steady-state of a power system given its physics and its logics. More practically, generations of practionners have set quasi-standard ways to describe them that allows to define precise rules.

Overall, tests should never be too tight and leniency is preferred to tightness in case approximations are needed.

# Branches

# Generators

# Loads

# Shunts

# Buses

The first law of Kirchhoff must be satisfied for every bus.

# Ratio tap transformers

Ratio tap transformers have a tap with a finite discrete number of position that allows to change its characteristics, especially the transformer ratio. Let assume that the logic is based on dead band: if the deviation between the measurement and the set point is higher than the dead band width, the tap position is increased or decreased of one unit.

As a result, a state is a steady state only if the regulated value is within the dead band or if the tap position is at minimum or maximum. To check this assertion, an upper bound of the value is needed. It is not know how the dead band width is set. Usual load flow solvers simply consider a continuous tap that is rounded afterwards. As a result, one should compute an upper bound of the effect of the rounding. Under the usual situation where the low voltage (side one) is controlled, the maximum effect is expected if the high voltage is fixed (usually it decreases) and if the network connected to the low voltage is an antenna. Neglecting the transformer impedance, the equations are:

With the current tap t, and if regulated side is side TWO:

U2(t) = rho(t)*U1

With the next tap, the new voltage would be:

U2(t+1) = rho(t+1)*U1 = rho(t+1)/rho(t)*U2(t)

We can therefore compute approximately the voltage increments corresponding to tap+1 and tap-1.

We then assume the "deadband" of the regulation to be equal to the voltage increase/decrease that can be performed with taps t+1 and t-1:

updeadband = -possibleDecrease = -min(U2(t+1)-U2(t), U2(t-1)-U2(t))

downdeadband = possibleIncrease = max(U2(t+1)-U2(t), U2(t-1)-U2(t))

Finally, we check that the voltage deviation (U2(t) - targetU2) stays inside the deadband. If deviation < 0, we must have |deviation| <= downdeadband, otherwise we must have |deviation| <= updeadband.

