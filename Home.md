Welcome to the Electronic-Gimbal wiki!

# Functional requirements
 - Rotate camera around two axes.
 - Wired control of PT(Z), focus, iris, ISO
 - Output SDI

# Quality requirements
**Electro Mechanical**
- Support cameras up to 3kg of size 126.9 mm x 95.6 mm x 316.4 mm (width x height x length)
- At least 30 Pan-tilt Operation Speeds between 0.08°/s to 60°/s
- Possibilities:
  - 2x BLDC + encoders (+ slipring on yaw)
  - U-bracket? motor both sides?
  - Controller (SimpleBGC/StormBGC?)
  - BeStableCam HORIZON H4/H6
  - DYS Summer Air/Saga
- Todo:
  - Make mock-up with StormBGC with simple motors + joystick
  - Check distance between COG & extremities of body
  - Find a way to buy parts separately (no need for imu, batteries, joystick, wireless, ...)

**Signaling**
- Response time for rotation commands must be < 20ms (debatable, maybe test this in simulator)
- Signals must be able to travel 100m
- Support control of 30 units over the same transport medium.
- Documentation of the control protocol for maximum interoperability.
- Possibilities:
  - Use PTZ control over second SDI (using BMD SDI ardu shield)
  - Use rPi/VoCore2/other for controlling cam
  - Use SimpleBGC for easy setup & driving of motors (use on-board accelero for up/down detection)
  - Use modified battery grip for power + control signals (plug & play: only connect grip + HDMI)
- Todo:
  - Check delay of joystick-MCU-Shield-SDI-Shield-MCU-motor (alternatives: use RS485 over XLR or ethernet)
  - Check usability of rPi/VoCore2/other vs embedded
  - Find pinout of batterygrip (USB available?)
  - Check controlling over USB (see RM-VPR1, NW-870, MK-A7IIR)
  - Check libgphoto2 with rPi/VoCore2/other for controlling over USB @dev1an
  - Find a lens motor for focus/zoom

**Possible topology**

| In: PowerCon +<br/>Cam SDI + Prg SDI               |                     | In: 12V + SDI + UART/I2C |                 | In: 8V + SDI + UART/I2C | |
| -------------------------------------------------- | :-----------------: | ------------------------ | :-------------: | -------------------------------------------------- | -------------------------------------------------- |
| BMD Ardu shield<br/>(out: UART/I2C)<br/>PSU (out: 12V) | Yaw<br />motor<br/> | U-bracket + BGC          | Tilt<br/>motor<br/>| BMD HDMI-SDI<br/>(out: HDMI)<br/>VoCore2 (out: USB) | _a7_ III<br/>Tele |