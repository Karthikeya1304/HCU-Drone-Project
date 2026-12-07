# Hexacopter props-off bench test (Cube Orange+, PX4, Jetson Orin Nano)

Status: draft checklist written 2026-12-07 from the parts list and PX4's
Cube Orange+ page. It has not been run on hardware. Items marked VERIFY
come from memory, so check them in the PX4 docs for the firmware version
you flash.

## Ground rules

-   Propellers are off for every step in this document. Remove them
    physically; do not rely on software settings.
-   Use USB power for configuration. Connect the battery only when a step
    says so.
-   Keep a LiPo bag nearby and never leave a connected or charging battery
    unattended.
-   If anything unexpected happens, stop and write it down before going on.

## 0. Weigh the real parts

The thrust margin in the plan is built from estimates. Replace them with
scale readings.

| Part | Planned (g) | Measured (g) |
|---|---|---|
| S550 frame with landing gear | 750 | |
| 6 motors | 318 | |
| 6 ESCs | 168 | |
| 6 propellers + adapters | 96 | |
| Battery 4S 10000 mAh | 850 | |
| Cube + carrier board | 73 | |
| Jetson Orin Nano kit | 176 | |
| Regulator, mounts, wiring, fuses | about 200 | |
| Onboard LiDAR (when chosen) | TBD | |

Total measured weight: ______ g. Target: at least 2:1 maximum thrust to
weight, using real thrust figures for your motor, propeller and battery.
The plan estimated about 1.9:1 without the sensor and about 1.7:1 with a
300 g sensor.

## 1. Flash PX4

-   Use PX4 v1.14 or newer, the first release with Cube Orange+ support.
    VERIFY the version.
-   Cube Orange+ and Cube Orange firmware are not compatible. If you build
    from source, the target is make cubepilot_cubeorangeplus.
-   Flash with QGroundControl over USB.
-   Pass: QGroundControl connects, shows the firmware version, and reports
    no errors.

## 2. Frame and motor order

-   Select a hexacopter X frame in QGroundControl (Vehicle Setup, Airframe).
    VERIFY the exact entry for the S550.
-   Check the motor numbering against PX4's hexarotor X diagram and wire
    the motors to MAIN OUT 1 to 6 accordingly.
-   With props off, use QGroundControl's motor test (Actuators page, VERIFY)
    at low values. Confirm each motor number spins the right motor and
    that CW and CCW directions match the diagram.
-   Pass: all six motors in the correct order and direction.

## 3. Power module

-   Plug the power module into POWER1. The PX4 docs give the input range
    as 4.1 to 5.7 V.
-   In QGroundControl set 4 cells and calibrate the voltage reading against
    a multimeter at the battery.
-   Set low-battery warnings and the failsafe action. VERIFY thresholds.
-   Pass: QGroundControl voltage is within about 0.1 V of the multimeter.

## 4. Sensors

-   Run gyro, accelerometer and level-horizon calibration.
-   The Cube has an internal compass. Calibrate it away from power cables
    and the Jetson. VERIFY whether you will use it, since external-vision
    yaw may replace it later.
-   Pass: all calibrations complete with no sensor warnings.

## 5. Radio and failsafes

-   Connect the receiver to the RC input and run radio calibration.
-   Assign a flight-mode switch and a kill switch you can reach instantly.
-   Set the RC-loss failsafe. Use Land as the failsafe action, because
    return-to-launch needs GPS.
-   Do not disable the data-link failsafe. The NAV_DLL_ACT 0 setting used
    in simulation is for simulation only.
-   Test: switch the transmitter off and confirm the failsafe triggers.
-   Pass: stick movement shows in QGroundControl, and the kill switch
    disarms the motors immediately.

## 6. ESC calibration

-   The SimonK ESCs take plain PWM. Follow QGroundControl's ESC
    calibration prompts exactly, with props off and the battery
    disconnected when told. VERIFY the steps.
-   Pass: all six ESCs respond the same in the motor test, including the
    minimum spin.

## 7. Jetson link

-   Wire a Jetson UART to TELEM2 on the Cube: TX to RX, RX to TX, and a
    common ground. Do not connect the 5 V pins together; power the Jetson
    separately. Per the PX4 docs TELEM2 is /dev/ttyS1 on the Cube, with 3.3 V
    signals.
-   In PX4 set the uXRCE-DDS configuration to TELEM2 (parameter
    UXRCE_DDS_CFG, VERIFY) and the baud rate (SER_TEL2_BAUD, VERIFY), then
    reboot the Cube.
-   On the Jetson, find the UART device (VERIFY: /dev/ttyTHS1 on the 40-pin
    header) and start the agent, matching the baud rate:

``` bash
MicroXRCEAgent serial --dev /dev/ttyTHS1 -b 921600
```

-   Check: ros2 topic list shows /fmu/out/... topics. Topic names can carry
    version suffixes, as in the simulation.
-   Pass: vehicle local position and vehicle status publish on the Jetson.

## 8. Jetson power

-   Set the regulator to 12 V and check it with a multimeter before
    connecting the Jetson. Check the dev kit input range in the datasheet
    (the plan says 9 to 20 V).
-   Fuse the regulator input.
-   Pass: the Jetson boots from the NVMe, stays cool for 15 minutes under
    load, and does not brown out when all motors spin in the motor test
    with props off.

## 9. Gate to the tethered hover

Only continue when every step above has passed, real weights are recorded
and the thrust margin is acceptable.

-   A pilot holds the RC transmitter with the kill switch, at all times.
-   Tether, propeller guards, spare props, and a LiPo bag nearby.
-   A large, clear area, with permission to fly there.
-   Check the current DGCA rules and registration. A drone of this weight
    should fall in the small category (VERIFY).

The tethered hover and the onboard LiDAR choice are separate steps and are
not covered here.
