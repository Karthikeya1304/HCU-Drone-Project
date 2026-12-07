# Hexacopter manual stage plan (S550, Cube Orange+, PX4)

Status: draft written 2026-12-07 from the parts list. It has not been run
on hardware. Items marked VERIFY come from memory or estimates, so check
them against the PX4 docs for the firmware you flash and against the real
parts.

Goal of this stage: a hexacopter that hovers steadily, is tuned, flies
well under manual control, and logs cleanly, with measured weight and
hover throttle. The Jetson, the LiDAR and the map are not part of this
stage. Do the props-off checks in docs/HEXACOPTER_BENCH_TEST.md first.

Name differences from the parts list: PX4 replaces ArduPilot, so
QGroundControl replaces Mission Planner, and Stabilize and AltHold become
Stabilized and Altitude. Position mode needs GPS.

## 1. Before assembly

-   Weigh every part and fill in the table in the bench checklist.
-   Check the PDB rating against the total current. The parts list leaves
    this open. Six motors can draw a large current together, so find the
    PDB rating and each ESC and motor maximum in their datasheets.
-   Check propeller clearance. By geometry, adjacent motors on a 550 mm hex
    are about 275 mm apart, so a 10 inch (254 mm) propeller leaves about
    2 cm. A 9 inch propeller is safer. VERIFY on the real frame.
-   Decide whether to add a GPS and compass. It costs about 30 g and gives
    Position mode for easier first flights and a reference track for the
    later map stage. The ADS-B carrier has a GPS1 port.

## 2. Assembly order

1.  Frame and landing gear. Confirm the power distribution board, or add
    one.
2.  Motors, with thread locker on the screws. Check that every motor
    turns freely.
3.  ESCs, secured with short wires, then solder the motor and power
    connections. Insulate each joint.
4.  Power module, battery connector and main power wiring. Do not connect
    the battery yet.
5.  Cube on its vibration-damped mount near the centre, arrow pointing
    forward, with power cables kept away from it.
6.  Receiver, buzzer, safety switch and telemetry radio. Mount the GPS and
    compass on a mast away from the power cables, if used.
7.  Cable management. Keep power cables away from the compass, and leave
    no loose wires near the propellers.
8.  Balance. Lift the frame at its centre with the battery fitted. Move the
    battery until the frame hangs level. A centre of gravity off the
    centre makes the motors work unevenly.

Propellers stay off until the checks in the bench checklist have passed.

## 3. PX4 setup for manual flying

-   Flash PX4 and set the frame, motor order, power module, sensors, radio
    and failsafes as in the bench checklist.
-   Put Stabilized, Altitude and, if you have a GPS, Position on a
    flight-mode switch. Put a kill switch on a separate switch you can
    reach instantly.
-   Set the RC-loss failsafe to Land and set the battery warnings so the
    drone lands before the pack is low. VERIFY the thresholds.
-   Test the failsafes with props off. Switch the transmitter off, and
    check the kill switch.
-   Keep the default tuning for the first flights. Do not run autotune
    until the drone hovers steadily. VERIFY the autotune procedure in the
    PX4 docs, and run it only in calm weather in a large open area.

## 4. Before every flight

-   Propellers are tight, correctly placed and spinning in the right
    direction for each motor, and not damaged.
-   Battery is charged, strapped down, and its voltage reads correctly in
    QGroundControl.
-   Frame, arms and motor screws are tight.
-   Kill switch and flight-mode switch tested on the ground.
-   Area clear of people and obstacles, with low wind.
-   Pilot holds the transmitter and has line of sight to the drone.
-   Spare propellers and a LiPo bag nearby.

## 5. First flights

Go one step at a time. Land after each step and check the log before the
next one.

1.  Tethered hover. A short tether and propeller guards if you have them.
    Lift a few centimetres. Watch for oscillation, yaw drift or one side
    dropping. Land.
2.  Low hover in Stabilized. About 0.5 to 1 m for 10 to 20 s. Note the
    throttle stick position needed to hover.
3.  Hover in Altitude mode, then in Position mode if you have a GPS.
4.  Slow movements, then yaw turns, then a wider area at low height.

Land immediately if you see growing oscillation, unexpected yaw, a motor
that sounds different, drift you cannot correct, or a failsafe warning.

## 6. Log review after each flight

Open the PX4 log (a .ulg file from the SD card or from QGroundControl) in
the PX4 Flight Review web tool. VERIFY the current address in the PX4 docs.

-   Vibration: high vibration spoils the later localisation, so fix it now
    with better damping, balanced propellers and tight screws.
-   Motor outputs: the six outputs should be similar. One that sits far
    higher points to the balance, a weak motor or a bad ESC calibration.
-   Hover throttle: lower is better. If the drone needs a high throttle to
    hover, there is no margin for the Jetson and sensor. VERIFY what limit
    you accept, and compare it with the plan, which estimated roughly
    1.7:1 to 1.9:1 thrust to weight.
-   Battery: the voltage under load and the sag, and the real flight time.
-   Estimator health and any warnings.

## 7. Payload test before the Jetson and sensor

Add a dummy weight equal to the Jetson, regulator, mounts and the chosen
LiDAR (the plan estimated about 311 g plus the sensor). Fix it in the
planned position and repeat steps 5.1 to 5.3 and the log review.

-   Check the balance again, and hover throttle, motor temperatures and
    flight time with the extra weight.
-   If the margin is too small, the options are a smaller battery, stronger
    motors or the larger Tarot X6 build in the plan.

## 8. Gate to the map stage

Move on only when all of these are true:

-   Steady hover in Stabilized and Altitude, with and without the dummy
    payload.
-   Hover throttle acceptable, with the vibration levels in the logs
    reviewed.
-   Failsafes tested: radio loss, low battery and the kill switch.
-   Real flight time measured, with a reserve.
-   Registration, campus permission and local rules checked. A drone of this
    weight should fall in the small category in India, with Digital Sky
    registration. VERIFY the current DGCA rules, and avoid restricted areas
    around airports.

The onboard LiDAR choice, the localisation against the saved map, and the
closed-loop flights are separate steps and are not covered here. The map
stage should begin with recording while you fly by hand, then localising
offline, before the drone is given any control.
