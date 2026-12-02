---
title: "Holding the Line: How Active Timers Work"
layout: default
nav_order: 4
---

<!--
IMAGE PLACEHOLDERS
Figures 1-4 and Tables 1-2 are placeholders. Replace each image path under images/
with your own link. Table data is kept in an HTML comment under each table placeholder.
-->

# Holding the Line: How an Active Timer Improves Electric Control Line Flight

*The math and physics behind an RPM-governed active timer for electric stunt.*

*by CircuitFlyer, aka Paul Emmerson (with a little help from my buddy Claude), Dec 2026*

A glow engine gives a stunt pilot a little speed regulation for free. It tends to slow in a climb and pick up in a dive, and its power curve does some of the work. An electric motor on a fixed throttle setting offers nothing comparable. It has no preference for a particular speed, and as the battery pack voltage sags through the flight, the same throttle setting delivers less and less.

An active timer closes that gap. It does more than start and stop the motor: it governs propeller RPM, and it biases the RPM target up in climbs and down in dives so the airplane holds a steadier speed through the pattern. This article walks through the physics and the math behind that idea. We will see why speed varies in the first place, what the lines and the circle force on us, how the two control loops fit together, and why a sensor that never measures airspeed or attitude can still do the job.

A note on sources. Very little about how commercial active timers work is published, so everything here is built from first principles and from experience developing my own timer. The numbers come from one sample airplane: 2 kg, on 19 m lines, flying 5.2 s laps. That works out to v = 2π·19/5.2 ≈ 23.0 m/s. Where a value is an assumption rather than a derivation, the text says so, and such values are used for illustrative purposes. Nothing here describes any particular product.

## Why speed varies in the pattern

Start with the energy balance along the flight path. In words, the useful power the propeller delivers has to cover three things: drag, climbing, and speeding up.

**P\_shaft · η\_prop = D·v + m·g·v·sinγ + m·v·dv/dt**

Here D is drag, v is speed, γ is the climb angle, and η\_prop is propeller efficiency. The middle term is the one that matters for a stunt pattern. In a vertical climb at 23.0 m/s, our 2 kg airplane needs an extra m·g·v ≈ 450 W just to gain height. A vertical dive hands the same 450 W back. If cruise drag power is around 250 W (an assumption; every airplane will be different), the climb demand is nearly twice what the airplane needs to cruise. With a fixed power setting, speed has to swing, and swing a lot.

It might seem that holding RPM constant would fix this. It helps, but not enough. A fixed-pitch propeller's thrust depends on its advance ratio, J = v/(n·D), where n is revolutions per second and D is the diameter. As the airplane slows in a climb, J falls and thrust rises. In a dive, J rises and thrust falls. A governed fixed-pitch prop is therefore partly self-stabilizing, but the effect is far smaller than the power swings above.

**Sidebar: the thrust curve.** A propeller's thrust coefficient, C\_T, is its thrust divided by ρ·n²·D⁴, where ρ is air density. For a fixed-pitch propeller, C\_T is highest when the airplane is not moving (J = 0) and falls as the advance ratio J rises, reaching zero thrust near the prop's pitch-to-diameter ratio or a little below it. At constant RPM, thrust is C\_T(J)·ρ·n²·D⁴, so it rises as the airplane slows and falls as it speeds up. That is a built-in correction with the right sign. This demonstrates why motor load increases in a climb. It is modest because over the speeds in a stunt pattern C\_T changes by a limited amount, while the climb and dive power swings are large.

## The circle sets the rules

### Ground speed is what counts

The lines tie the airplane to the pilot's hand, so the airplane's path over the ground is the circle. Lap time, centripetal acceleration, and line tension all depend on ground speed, not airspeed. In still air the two are the same. In wind they are not, and that difference will matter later.

### Which acceleration points where

There is a common point of confusion about the centripetal acceleration, so it is worth being careful.

In a steady circle at constant elevation ε, the full acceleration vector is horizontal and points at the vertical axis. Its size is v²/(r·cos ε), where r is the line length.

But the lines do not point at that axis. They point at the pilot. The component of acceleration along the line, toward the pilot, is v²/r. This holds for any path on the hemisphere, including climbs and loops, where v is the speed along the path. The remaining part of the acceleration lies along the surface of the sphere, and the lines do not supply it. Lift, thrust, and gravity do.

The sensor we will use in a moment measures along the line, so v²/r is the term that matters.

![Figure 1: Free-body diagram at 45° elevation. Tension T and the v²/r acceleration both act along the line toward the pilot; gravity m·g acts straight down. Side panel: T + m·g·sinε = m·v²/r, sinε = z/r, T/m = v²/r − g·z/r.](/assets/images/figure-1-free-body-diagram.png)

*Figure 1: Free-body diagram at 45° elevation. Tension and the v²/r acceleration both act along the line toward the pilot; gravity acts straight down.*

### Line tension on the hemisphere

With taut lines, the pull of the lines on the airplane, T (the line tension, in newtons), balances the other forces along the line. With m the airplane's mass, g = 9.81 m/s², and r the line length, the balance is

**T + m·g·sinε = m·v²/r**

and sin ε = z/r, where z is the airplane's height above the pilot's hand. Dividing by mass gives tension per unit mass:

**T/m = v²/r − g·z/r**

The first term depends on speed. The second depends on height, and it is a subtraction: with increasing altitude, gravity helps pull the airplane toward the pilot, so the lines have less to do.

For our sample airplane in still air:

- At the horizon, v²/r ≈ 27.7 m/s², or 2.8 g. That is about 55 N of line tension.
- At 45° elevation, the height term subtracts about 0.7 g, leaving about 2.1 g, or 42 N.
- At the zenith, the height term subtracts a full 1 g, leaving about 1.8 g, or 36 N.

Tension also scales with the square of speed, so a 10% speed change gives roughly a 21% tension change. That is the physical reason to add RPM in climbs and trim it in dives: it keeps both speed and line tension from wandering.

### What wind does

Wind adds to or subtracts from ground speed around the lap. Flying with a direct tailwind (the airplane heading the same way the wind blows), ground speed is airspeed plus wind, and the lines must supply m·v\_g²/r at the higher ground speed v\_g. For a 3 m/s wind on a 23 m/s airplane, taken at its instantaneous worst case, centripetal force is about 28% above the calm-air value with a tailwind and 24% below it with a headwind. With a tailwind, centripetal force is about 69% above that with a headwind.

That is an upper bound. Drag and inertia smooth the ground-speed swing, so the real variation is smaller, but the direction is the same: traveling with a tailwind is the high centripetal force point of the lap.

### The accelerometer is not a tension gauge

It is tempting to say the lateral accelerometer simply reads line tension. It does not. Line tension is the dominant force along the lateral axis, so the reading follows it to first order, but other things creep in:

- **Aerodynamic side force.** In wind, sideslip varies around the circle, most at the crosswind points. Side force F\_side on the fuselage, fin, and wing, taken as positive away from the pilot, adds to the tension the lines must carry, T = m·a + F\_side, where a = v²/r − g·z/r. It does not add to the sensor reading. The pilot's handle feels T, while the sensor reads (T − F\_side)/m = a.
- **Line angle.** Yaw and lead-out position put the lines at an angle to the lateral axis, so the sensor sees a component, T·cos θ, and θ changes slightly with velocity.

The sensor is inertial: it measures the airplane's motion over the ground and knows nothing about the wind. As we will see, that is exactly what we want.

## The inner loop: governing RPM

An active timer is really two controllers, one inside the other. The inner loop governs propeller RPM against battery voltage sag, temperature, and load.

The motor and propeller together behave like a spinning inertia with a driving torque and a load torque:

**J\_r · dω/dt = K\_t · I − Q\_prop(ω, v)**

Because the rotor and propeller inertia is small, the time constant is only tens of milliseconds. The airplane's speed, by contrast, responds over seconds. That is roughly a hundred-to-one separation, and it is the key idea of this article: because the RPM loop is so much faster than the airplane, the two loops can be designed independently, as a cascade. The outer loop treats the governor as if it delivered the commanded RPM instantly.

![Figure 2: The two nested loops. Outer loop (seconds): accelerometer, filter and d/dt (low-pass only), bias law (deadband, clamp), setpoint (base RPM + bias). Inner loop (tens of ms): RPM governor (PI + feedforward), power stage (duty cycle), motor and prop (RPM out), with RPM feedback from the motor (A: motor voltage, B: ESC tach). The airplane's speed and height feed back to the accelerometer.](/assets/images/figure-2-nested-loops.png)

*Figure 2: The two nested loops. The outer loop shapes the RPM target from the lateral signal over seconds; the inner loop holds that RPM within tens of milliseconds.*

The controller itself is simple: a PI (Proportional/Integral) control loop with feedforward from a throttle-to-RPM map. The feedforward proportional term gives a fast response, and the integral term removes steady error as the pack voltage sags.

One limit deserves attention. When the throttle command (duty cycle) reaches 100%, the governor has no more authority; it cannot add RPM it does not have the voltage for. This is most critical near the end of the flight when battery voltage is low.

## Getting RPM: two ways to build the governor

A governor needs an RPM measurement. There are two common architectures.

**A. Governor inside the timer, using motor winding voltage feedback.** A motor phase voltage carries the electrical frequency, f\_e = (pole pairs) · RPM / 60, which gives a tachometer with no added sensor. Switching noise from the PWM drive has to be filtered. The signal conditioning circuitry needs careful consideration to handle a wide range of battery voltages. A big advantage is the ability to add prop strike protection without relying solely on ESC overcurrent protection.

**B. An ESC with a built-in governor.** The timer sends a throttle command that the ESC interprets as an RPM target. This is simpler, and it uses the ESC's own commutation timing. The price is visibility and tuning access: the timer cannot see what the governor is doing inside the ESC and cannot directly sense the motor RPM.

In both cases, most ESCs do apply a small amount of throttle input smoothing or rate limiting. This can influence the governor reaction time. Using a 50 Hz servo-style signal that updates every 20 ms, this latency is tolerable next to the airplane's speed response of seconds.

![Table 1: Comparison of the two governor architectures (A: governor in the timer; B: governor in the ESC) across RPM measurement, correcting an RPM error, applying a bias change, tuning access, visibility, protection, and failure modes.](/assets/images/table-1-governor-architectures.png)

<!--
TABLE 1 DATA
Feature | A. Governor in the timer | B. Governor in the ESC
RPM measurement | Motor phase voltage frequency; signal conditioning must handle a wide range of battery voltages | The ESC's own commutation timing; the timer cannot directly sense motor RPM
Correcting an RPM error | Passes through the throttle link: one frame (20 ms at 50 Hz) plus any ESC input smoothing | Happens inside the ESC, so it is fast (assumed)
Applying a bias change | Changes the timer's own target, then crosses the same throttle link | Crosses the throttle link and the ESC's smoothing before the governor sees it
Tuning access | Full, in the timer | Limited to what the ESC exposes
Visibility | The timer sees RPM and can log it | The timer cannot see what the governor is doing
Protection | Can add prop-strike protection without relying only on ESC overcurrent protection | Relies on the ESC's own protection
Failure modes (assumed) | A noisy or lost phase signal must fall back safely | A misbehaving ESC governor is invisible to the timer ESC cost|\$|$$$
-->

*Table 1: The two governor architectures compared.*

## The outer loop: biasing RPM from the lateral accelerometer signal

The outer loop decides what RPM the governor should target. The obvious approach would be to work out whether the airplane is climbing or diving and add or remove RPM accordingly. It turns out there is a better way, and it avoids the hardest part of that problem.

### Why not estimate attitude?

An accelerometer measures specific force, not gravity. Thrust, drag, and maneuver loads along the longitudinal axis swamp the gravity component, so any pitch estimate built from it is contaminated. Worse, in a dive the airplane is close to free fall, and the axes that would sense gravity read nearly zero. The estimate is weakest exactly when the bias matters most.

The alternative is to stop estimating and measure something the lines already provide.

### The lateral axis as a line-tension proxy

The lateral axis points along the lines. It is also the airplane's pitch axis, so pitching rotates the airplane about it and the axis stays aimed at the pilot. Pitch attitude does not corrupt the reading. The lines are the dominant force along that axis, so the sensor follows tension per unit mass even in free fall.

From the earlier equation, the reading is approximately a\_lat ≈ v²/r − g·z/r: about 2.8 g at the horizon, falling to 1.8 g at the zenith. Because of the caveats above, this is not the true line tension, but the bias law does not need tension. It needs ground-speed change and height change, which the inertial signal carries.

### Why the rate of change is the useful quantity

The timer does not use the signal's level. It uses how fast the level is changing. Slipping back to your high school calculus class, differentiating gives

**da/dt = (2v/r)·dv/dt − (g/r)·dz/dt**

There are two terms, and they play different roles.

- **The height term** is proportional to vertical speed. It appears the moment a climb begins, before any speed has been lost, so it works as a feedforward.
- **The speed term** is proportional to acceleration along the path. It sees speed already bleeding away, so it works as feedback.

In a climb both terms are negative, and in a dive both are positive, so they reinforce each other. Differentiating also removes the large steady level, which depends on line length, lap time, and flying height. No absolute sensor calibration is needed.

For the sample airplane, g/r ≈ 0.52 s⁻¹, so a vertical climb at 23.0 m/s gives about −11.9 m/s³ from the height term. A 2 m/s² loss of speed adds about −4.8 m/s³, for roughly −16.7 m/s³ in total. Note the units, meters/second cubed. This is a rate of change in acceleration. From an aviation perspective, the calculated results could be construed as being similar to a vertical speed indicator.

There is a satisfying link back to the energy balance. Multiply the height part of da/dt by m·r and you get m·g·dz/dt, which is exactly the extra climb power. The signal is proportional to the extra power the airplane needs, which is why a bias proportional to da/dt makes physical sense.

**Sidebar: why z instead of an elevation angle.** The height term could be written with the elevation angle ε, since z = r·sin ε. The trouble is at the top of the hemisphere. Elevation cannot exceed 90°, so an airplane flying over the zenith sees ε rise to 90° and then fall again, with dε/dt reversing sign abruptly. Height has no such kink: z rises smoothly to its maximum and falls, and dz/dt is simply the airplane's vertical speed. Writing the term with z keeps the math smooth all the way over the top.

### Conditioning the signal, and accepting latency

Differentiation is dangerous because it multiplies a signal's amplitude by its frequency. Before it can be used, the signal has to be filtered.

**What the filter has to do.** The content we care about is slow: climbs, dives, and the lap rate all live at about 3 to 5 Hz or less, and the lap rate itself is only about 0.19 Hz. Propeller and motor vibration sits at hundreds of hertz, far above. A low-pass filter alone can separate the two bands.

The filter must come before the differentiator. A 0.5 g vibration at 160 Hz, differentiated, becomes about 4,900 m/s³. That is hundreds of times the 17 m/s³ climb signal. With a filter corner near 5 Hz, the vibration left after differentiation depends on how many poles the filter has:

![Table 2: Vibration left after differentiation for a 5 Hz filter corner, by number of poles (assumed 0.5 g at 160 Hz): 1 pole about 154 m/s³; 2 poles about 4.8 m/s³; 4 poles about 0.005 m/s³.](/assets/images/table-2-filter-poles-vibration.png)

<!--
TABLE 2 DATA
Poles | Vibration after differentiation (assumed 0.5 g at 160 Hz)
1 | about 154 m/s³
2 | about 4.8 m/s³
4 | about 0.005 m/s³
-->

*Table 2: Vibration after differentiation, by filter order.*

Two to four poles are needed, depending on how much vibration reaches the sensor. Bottom line: always balance your propellers.

**Why the latency cannot be removed.** Every filter that rejects noise also delays the signal, and there is no way around it.

- A causal filter only sees the past. To tell a real change from noise, it has to accumulate enough samples, and that takes time.
- Rejection and delay are tied together. Any causal filter that attenuates high frequencies also delays the low frequencies it passes, because its amplitude and phase responses are linked (Bode's gain-phase relation). Steeper rejection costs more delay. For a 5 Hz Butterworth corner, the low-frequency delay is about 32 ms for one pole, 45 ms for two, and 83 ms for four.
- Differentiating makes it worse. It amplifies noise in proportion to frequency, so the filtering has to come first and its delay is built into the chain.
- Prediction does not rescue us. A lead term or predictor can cancel the lag, but it amplifies the same high-frequency content the filter removed. It trades the lag back for noise.

So the design choice is where to put the corner. Raise it as far as vibration allows, then accept the delay that results.

For context, the airplane's speed responds over seconds, so a delay of tens of milliseconds is small against that. It matters most in fast maneuvers, such as a square loop.

**A worked example: an inside loop.** Take a 13.4 m loop that peaks at 45° elevation. At 23 m/s it takes about 1.85 s. Our illustration uses a deliberately heavy single-pole filter with a 0.15 s time constant (a corner of about 1 Hz), chosen so the latency is easy to see. For comparison, the figure also shows the unfiltered signal and a 4-pole, 5 Hz Butterworth filter.

The bias lags the signal by about 0.15 s. In that time the airplane travels about 3.4 m, roughly 8% of the loop. The consequence shows up at the top: when da/dt crosses zero just after the airplane passes the highest point, the filtered bias is still positive. It keeps adding RPM for a moment into the start of the dive, when the RPM should already be coming off. A 4-pole filter with a 5 Hz corner would lag by about 83 ms. That is longer than a single pole at the same 5 Hz corner (about 32 ms), but about half the 0.15 s of the 1 Hz filter used in the figure. The 0.15 s comes from the low corner, not from the number of poles. Extra poles buy vibration rejection at the cost of more lag, and the lag is never zero.

![Figure 3: Loop trace, four stacked panels over 4 seconds for a 13.4 m loop peaking at 45°: elevation (°), lateral signal (g), da/dt (m/s³) unfiltered and with a single-pole 1 Hz and a 4-pole 5 Hz filter, and RPM bias (% of cruise RPM) for both filters. A dashed vertical line marks the top of the loop.](/assets/images/figure-3-loop-trace.png)

*Figure 3: Loop trace. From top to bottom: elevation, lateral signal, filtered derivative, and RPM bias for a 13.4 m loop peaking at 45°. The unfiltered derivative crosses zero shortly after the top; the 4-pole 5 Hz filter delays that crossing by about 80 ms and the 1 Hz single-pole filter by about 140 ms. Assumed values: a 2 m/s speed dip with a 0.35 s lag, a gain of 0.45 % RPM per m/s³, and a 0.5 m/s³ deadband.*

**Lap-frequency content: wind helps.** Wind makes ground speed ripple once per lap, about 0.19 Hz here, and the lateral axis sees it. It is far below the filter corner, so it passes nearly unchanged. Because the bias responds to the rate of change of ground speed, it counters the ripple: RPM is added as the airplane slows with a headwind and removed as it speeds up with a tailwind. That is exactly what holds ground speed steady, so the lap-frequency content should not be filtered out.

The timing works in our favour. With an assumed speed time constant of 2 to 3 s, the airplane's own lag at 0.19 Hz is about 65 to 75°, and the 90° lead of the derivative offsets most of it. That leaves perhaps 15 to 25° of error, and filter lag at 0.19 Hz eats into that margin: about 2° for a single-pole 5 Hz filter and about 10° for the heavy 1 Hz filter in the loop example.

The size of the correction is modest. A 3 m/s wind produces up to ±3 m/s of instantaneous ground-speed ripple, but drag and inertia attenuate it by a factor of 3 to 4, so about ±1 m/s is plausible. That differentiates to roughly 3 m/s³, against about 17 m/s³ for a vertical climb. It is a gentle, continuous correction.

One related point: the aerodynamic side force from earlier also varies once per lap, most strongly at the crosswind points. It changes the tension in the lines but not the accelerometer reading, so it does not appear in the signal. The pilot's hand feels it; the sensor does not.

**Validity gating.** If the lateral signal collapses toward zero, the lines have gone slack, and the derivative will spike. The amount of bias should be constrained.

### The bias law

The law itself is short:

**ΔRPM = −K · (da/dt)\_filtered**

The bias is positive in climbs and negative in dives. A bias proportional to −dv/dt also acts like added virtual inertia: gusts and wind ripple move ground speed less, as if the airplane were heavier. Added inertia is stable, so this term alone should not cause oscillation.

A practical implementation adds a deadband so small ripples do not move the throttle, a rate limit, and a clamp on total bias. Separate gains for climbs and dives are possible, since drag grows with v² while propeller thrust fades as advance ratio rises.

**A ceiling for the gain.** With thrust scaling as n² at fixed advance ratio, fully compensating an extra power ΔP needs n/n₀ ≈ √(1 + ΔP/P\_drag). For the 450 W vertical climb and the assumed 250 W cruise drag power, that is about 1.7 times cruise RPM, far beyond the headroom a real system has. Practical gains are a fraction of that ceiling and are set at the field. Some speed change is acceptable.

A few more points:

- **Timing.** The RPM loop responds in tens of milliseconds and the airplane's speed in seconds, so the bias takes effect well inside the airplane's time constant. The limit is filter latency, not the motor.
- **Headroom.** The bias is clipped to the governor's remaining duty-cycle margin. A climb is where a sagging pack shows up first, as bias that can no longer be delivered.
- **What it cannot do.** The law responds to rate of change only. It reduces ripple but cannot restore a steady offset; that is the governor's job.
- **Airspeed pays for it.** Holding ground speed constant in wind means airspeed swings by about ±W each lap, so control response and lift would vary around the circle. Partial correction is the realistic outcome.

### Limitations worth stating plainly

- **The reading is not tension.** Aerodynamic side force, strongest at the crosswind points in wind, adds to or subtracts from line tension without changing the accelerometer reading. The sensor reports the airplane's motion, not the tension. Sweepback, lead-out, and yaw or crab shift the alignment between the lines and the sensor axis. The error is largest in strong crosswind.
- The two terms in the derivative cannot be separated. Anything that changes ground speed, such as a gust or a movement of the pilot's hand, also moves the signal.
- The signal is inertial. It cannot see airspeed changes that do not change ground speed.
- Filter latency is unavoidable and limits how tightly the bias can follow fast maneuvers.
- Line sag adds small cosine errors.

### Where this might go next

Everything above is driven by the sensor. A programmed maneuver schedule, which would add RPM at chosen points in a maneuver to improve line tension, has yet to be attempted. The lateral signal combined with a gyro's yaw rate for lap and corner phase might help the timer work out where in a maneuver the airplane is. Combined with machine learning this would be interesting speculation for a future project.

## The timer half: sequencing and energy

The governor does the speed regulation, but the unit is still a timer, and the flight needs a beginning and an end: a start-up ramp, the run, a pre-landing warning, and motor stop.

The energy used in a flight is the integral of voltage times current, E = ∫V·I dt, compared against pack capacity. Governing changes the energy picture. Holding RPM against sag, plus the bias in climbs, means the system draws more current late in the flight than an unregulated one would.

The headroom limit from the inner loop matters here too. Figure 4 shows an illustration with assumed values: a motor that needs an effective 16.5 V at cruise and 20.5 V at the climb peak. Duty cycle is the required voltage divided by loaded pack voltage, so as the pack sags, the climb-peak demand crosses 100% duty near 20.5 V while cruise still has about 20% headroom. The first sign of a depleted pack is the bias that can no longer be delivered.

![Figure 4: Governor headroom versus loaded pack voltage (23 V down to 18 V). Cruise duty rises from about 72% to 92%. Climb-peak duty rises from about 89% and crosses the 100% duty limit at 20.5 V, where cruise still has 19.5% headroom.](/assets/images/figure-4-governor-headroom.png)

*Figure 4: Governor headroom versus pack voltage. Cruise and climb-peak duty cycle against loaded pack voltage, with the 100% duty limit marked. The required voltages (16.5 V at cruise, 20.5 V at the climb peak) are assumed.*

## Putting numbers together

Here is the sample airplane in one place: 2 kg, 19 m lines, 5.2 s laps, 23.0 m/s, and 2.8 g at the horizon.

- **Power.** Cruise drag power is assumed at 250 W. A vertical climb adds about 450 W, and a vertical dive returns it.
- **Tension.** About 55 N at the horizon, 42 N at 45°, and 36 N at the zenith.
- **The loop.** The 13.4 m loop peaks at 45° and takes about 1.85 s. The unfiltered derivative reaches roughly −17 m/s³ on the way up, which matches the vertical-climb estimate. The bias is positive on the way up and negative on the way down.
- **Filters.** The heavy 1 Hz single-pole filter lags about 0.15 s. A 4-pole 5 Hz filter lags about 83 ms and rejects 160 Hz vibration almost completely.
- **Wind.** In a 3 m/s wind, tension peaks with a tailwind, and the bias counters the ground-speed ripple at the cost of airspeed variation, while the side force noted above changes the tension but not the sensor reading.

## Setting it up at the field

Tuning is a sequence, and the order matters.

- Set the base RPM first. Governor mode only, all active bias gains set to 0 or off.
- Trim the airplane. Active features are not intended to improve a poorly trimmed airframe.
- Then set the climb and dive bias gains one at a time.
- Lastly, set the other active features that the timer may incorporate.

Common problems include a sensor that is not aligned with the lines, vibration leaking past the filter, line sag, a pack sagging past its headroom, and a lap-frequency ripple on windy days that is mostly real ground-speed change, with some leakage if the sensor is misaligned.

## What the math buys

The result is an airplane that behaves the same on lap 1 and lap 40: steadier speed through the pattern, more consistent line tension, and a pilot who can fly the airplane rather than the battery. The ideas are not exotic. A fast inner loop holds RPM, a slow outer loop shapes the target from a signal the lines already provide, and an honest accounting of latency keeps the design realistic. The next step is probably a timer that knows where it is in a maneuver, not just how the airplane is moving.

If you would like to dive a little further, some research topics include: a classical control text, a text on digital filter design and group delay, motor and propeller test data, and accelerometer datasheets.
