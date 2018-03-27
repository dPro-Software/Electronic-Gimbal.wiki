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
  - Check distance COG-extremities of body
  - Find a way to buy parts separately (no need for imu, batteries, joystick, wireless, ...)
  - Make mock-up with StormBGC with simple motors + joystick

**Signaling**
- Response time for rotation commands must be < 20ms (debatable, maybe test this in simulator)
- Signals must be able to travel 100m
- Support control of 30 units over the same transport medium.
- Documentation of the control protocol for maximum interoperability.
- Possibilities:
  - Use rPi/other for ethernet + controlling motors + controlling cam
  - Use SimpleBGC for ease of use (how to connect ethernet? -> use XLR?)
  - Do power + control signals with modified battery grip (plug & play: only connect grip + HDMI)
- Todo:
  - Check delay of joystick-MCU-Ethernet-MCU-motor (alternative: use RS485 over XLR)
  - Check usability of rPi/other vs embedded
  - Find pinout of batterygrip
  - Check controlling over USB (see RM-VPR1, NW-870, MK-A7IIR)
  - Check libgphoto2 with rPi/other vor controlling over USB
  - Find a lens motor for focus/zoom

**Possible topology**

(PowerCon + 2x SDI)
* BMD Ardu shield _-> UART_
* PSU 12V _-> 12V_

(12V + SDI + UART)
* Yaw motor + BGC + tilt motor

(8V + SDI + UART)
* BMD H* DMI-SDI _-> HDMI_
* rPi/other _-> USB_

(HDMI + USB + PWR)
* Sony a7