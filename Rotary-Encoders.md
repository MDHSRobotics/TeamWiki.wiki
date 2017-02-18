Rotary (or shaft) encoders are commonly used in servo motors to converts the angular position of a shaft/axle to an analog or digital code

There are two primary types of rotary encoders:
* Absolute

     Indicates the current position of the shaft

* Incremental (or relative)

     Only reads the motion, which is used later to get the speed, distance, position, etc. Used when a shaft’s rotation is unlimited and needs to be read.


# Different Types of Encoders

|  Conductive 	| Optical  	| On Axis Magnet  	|Off Axis Magnet|
|---	|---	|---	|---	|---	|
|Copper tracks are put on a PCB and used to encode the info   	| Done by shining a light on a photodiode through slits in a disc    	|   Uses a specially magnetized 2 pole neodymium magnet.	| Uses a rubber bonded ferrite magnet attached to a metal hub  	|   	|
|Fairly Rare   	|   Common  	| Requires a custom motor shaft  	|  Flexible to be used in many applications, can be programmed to accept many pole widths 	|   	|
|   	| Sensitive to dust	|   	|  less fragile than optical 	|   	|


# Ways to Encode Shaft Position

## Standard Binary Encoding

![](https://github.com/MDHSRobotics/TeamWiki/blob/master/images/Standard%20Binary%20Encoding.png)

Uses 3-Bit Binary

| Sector | Contact 1 | Contact 2 | Contact 3 | Angle   |
|--------|-----------|-----------|-----------|---------|
| 0      | off       | off       | off       | 0-45    |
| 1      | off       | off       | on        | 45-90   |
| 2      | off       | on        | off       | 90-135  |
| 3      | off       | on        | on        | 135-180 |
| 4      | on        | off       | off       | 180-225 |
| 5      | on        | off       | on        | 225-270 |
| 6      | on        | on        | off       | 270-315 |
| 7      | on        | on        | on        | 315-360 |


--

## Gray Encoding
![](https://github.com/MDHSRobotics/TeamWiki/blob/master/images/Gray%20Encoding.png)

Uses 3-Bit Binary

| Sector | Contact 1 | Contact 2 | Contact 3 | Angle   |
|--------|-----------|-----------|-----------|---------|
| 0      | off       | off       | off       | 0-45    |
| 1      | off       | off       | on        | 45-90   |
| 2      | off       | on        | on        | 90-135  |
| 3      | off       | on        | off       | 135-180 |
| 4      | on        | on        | off       | 180-225 |
| 5      | on        | on        | on        | 225-270 |
| 6      | on        | off       | off       | 270-315 |
| 7      | on        | off       | off       | 315-360 |

##US DIGITAL E4T-360-250 ENCODER IS AN INCREMENTAL ENCODER

* encoder enc;
* enc = new Encoder(0, 1, false, Encoder.EncodingType.k4X);
* Encoder sampleEncoder = new Encoder(0, 1, false, Encoder.EncodingType.k4X);
* sampleEncoder.setMaxPeriod(.1);
* sampleEncoder.setMinRate(10);
* sampleEncoder.setDistancePerPulse(5);
* sampleEncoder.setReverseDirection(true);
* sampleEncoder.setSamplesToAverage(7);
* Encoder sampleEncoder = new Encoder(0, 1, false, Encoder.EncodingType.k4X);
* sampleEncoder.reset();
* Encoder sampleEncoder = new Encoder(0, 1, false, Encoder.EncodingType.k4X);
* int count = sampleEncoder.get();
* double distance = sampleEncoder.getRaw();
* double distance = sampleEncoder.getDistance();
* double period = sampleEncoder.getPeriod();
* double rate = sampleEncoder.getRate();
* boolean direction = sampleEncoder.getDirection();
* boolean stopped = sampleEncoder.getStopped();

##How to Analog the Code (only for Absolute Encoders)
* AnalogInput ai;
* ai = new AnalogInput(0);
* AnalogInput exampleAnalog = new AnalogInput(0);
* int bits;
* exampleAnalog.setOversampleBits(4);
* bits = exampleAnalog.getOversampleBits();
* exampleAnalog.setAverageBits(2);
* bits = exampleAnalog.getAverageBits();
* AnalogInput.setGlobalSampleRate(62500);
* AnalogInput exampleAnalog = new AnalogInput(0);
* int raw = exampleAnalog.getValue();
* double volts = exampleAnalog.getVoltage();
* int averageRaw = exampleAnalog.getAverageValue();
* ouble averageVolts = exampleAnalog.getAverageVoltage();
* AnalogInput exampleAnalog = new AnalogInput(0);
* exampleAnalog.setAccumulatorInitialValue(0);
* exampleAnalog.setAccumulatorCenter(2048);
* exampleAnalog.setAccumulatorDeadband(10);
* exampleAnalog.resetAccumulator();
* AnalogInput exampleAnalog = new AnalogInput(0);
* long count = exampleAnalog.getAccumulatorCount();
* long value = exampleAnalog.getAccumulatorValue();
* AccumulatorResult result = new AccumulatorResult();
* exampleAnalog.getAccumulatorOutput(result);
* count = result.count;
* value = result.value;

##Terms and WhatNot
* Max Period - The maximum period (in seconds) where the device is still considered moving. This value is used to determine the state of the getStopped() method and effect the output of the getPeriod() and getRate() methods. This is the time between pulses on an individual channel (scale factor is accounted for). It is recommended to use the Min Rate parameter instead as it accounts for the distance per pulse, allowing you to set the rate in engineering units.
* Min Rate - Sets the minimum rate before the device is considered stopped. This compensates for both scale factor and distance per pulse and therefore should be entered in engineering units (RPM, RPS, Degrees/sec, In/s, etc)
* Distance Per Pulse - Sets the scale factor between pulses and distance. The library already accounts for the decoding scale factor (1x, 2x, 4x) separately so this value should be set exclusively based on the encoder's Pulses per Revolution and any gearing following the encoder.
* Reverse Direction - Sets the direction the encoder counts, used to flip the direction if the encoder mounting makes the default counting direction unintuitive.
* Samples to Average - Sets the number of samples to average when determining the period. Averaging may be desired to account for mechanical imperfections (such as unevenly spaced reflectors when using a reflective sensor as an encoder) or as oversampling to increase resolution. Valid values are 1 to 127 samples.
* Count - The current count. May be reset by calling reset().
* Raw Count - The count without compensation for decoding scale factor.
* Distance - The current distance reading from the counter. This is the count multiplied by the Distance Per Count scale factor.
* Period - The current period of the counter in seconds. If the counter is stopped this value may return 0. This is deprecated, it is recommended to use rate instead.
* Rate - The current rate of the counter in units/sec. It is calculated using the DistancePerPulse divided by the period. If the counter is stopped this value may return Inf or NaN, depending on language.
* Direction - The direction of the last value change (true for Up, false for Down)
* Stopped - If the counter is currently stopped (period has exceeded Max Period)

### References

####Read
* [FRC Website: encoders] (http://wpilib.screenstepslive.com/s/4485/m/13809/l/599717-encoders-measuring-rotation-of-a-wheel-or-other-shaft)
* [How to Code an Encoder] (http://www.tetrixrobotics.com/GettingStartedGuide/files/addons/encoders/Programming/programmingGuides/RC_ProgGuide.pdf)
* [Wikipedia] (https://en.wikipedia.org/wiki/Rotary_encoder)
* [Absolute vs. Incremental] (https://www.posital.com/en/products/absolute-encoders/absolute-vs-incremental.php)
* [Andy Mark: US Digital E4T-360-250 Encoder] (http://www.andymark.com/E4T-OEM-Miniature-Optical-Encoder-Kit-p/am-3132.htm)
* [More about US Digital E4T-360-250 Encoder] (http://www.usdigital.com/products/e4t)

####Watch
* https://youtu.be/cn83jR2mchw
* https://youtu.be/RiDyHaKtiMQ

