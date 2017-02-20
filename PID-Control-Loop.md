[Home](Home) / [References](References)

#PID Explained
* P Gain: Kp constant to use when control mode is a closed-loop mode.
* I Gain: KI constant to use when control mode is a closed-loop mode.
* D Gain: KD constant to use when control mode is a closed-loop mode.
* Feed Forward Gain: KF constant to use when control mode is a closed-loop mode.
* I Zone: Integral Zone. When nonzero, Integral Accumulator is automatically cleared
when the absolute value of Closed-Loop Error exceeds it.
* (Closed-Loop) Ramp Rate: Ramp rate to apply when control mode is a closed-loop
mode.
* Allowable Closed-Loop Error: When Closed-Loop Error’s magnitude is less than this
signal, Integral Accum and motor output are auto-zeroed during closed-loop.
* Peak Closed-Loop Output: Caps the maximal or peak motor-output during closed-loop.
* Nominal Closed-Loop Output: Promotes the minimal or weakest motor-output during
closed-loop.



![](https://github.com/MDHSRobotics/TeamWiki/blob/master/images/RTEmagicC_CTL1504_WEB_F3_PID_DISCRETE_DeltaComputer-x1-feedforward_motion.jpg.jpg?raw=true)



#References
https://www.youtube.com/watch?v=UR0hOmjaHp0

https://www.youtube.com/watch?annotation_id=annotation_891845&feature=iv&src_vid=UR0hOmjaHp0&v=XfAt6hNV8XM



![](http://i.imgur.com/IBMUH17.jpg)



https://github.com/CrossTheRoadElec/FRC-Examples/blob/master/JAVA_VelocityClosedLoop/src/org/usfirst/frc/team469/robot/Robot.java



Sample Code (Courtesy of an image to text converter)

`double currentAmps = _talons[masterId].getOutputCurrent();`
`double outputV = _talons[masterId].getOutputVoltage();`

`double busV = _talons[masterId].getBusVoltage();`

`double quadEncoderPos = _talons[masterId].getEncPosition();`
`double quadEncoderVelocity = _talons[master1d].getEchelocity();`
`int analogPos = _talons[masterId].getAnalogInPosition();`

`int analogVelocity = _talons[masterId].getAnalogInVelocity();`
`double selectedSensorPos = _talons[masterId].getPosition();`
`double selectedSensorSpeed = _talons[master1d].getSpeed();`

`int closeLoopErr = _talons[masterId].getClosedLoopError();`

`if(bEverySecond){`
`System.out.print1n("currentAmps" + currentAmps);`
`System.out.print1n("outputv:" + outputv);`
`System.out.println("output%:" + 100*(outputV / busV) );`
`System.out.print1n("busv:" + busV);`
`System.out.print1n("");`
`System.out.print1n("quadEncoderPos:`
`System.out.println("quadEncoderVelocity:`
`System.out.print1n("");`
`System.out.print1n("analogPos:`
`System.out.print1n("analogVelocity:`
`System.out.println("");`
`System.out.print1n("selectedSensorPosz + selectedSensorPos);`
`System.out.print1n("selectedSensorSpeed:" + selectedSensorSpeed);`
`System.out.print1n("");`
`System.out.print1n("closeLoopErr:`

`+ quadEncoderPos);`
`“ + quadEncoderVelocity);`

`//kevin is a _______!

`+ analogPos);`
`“ + analogVelocity);`

`+ closeLoopErr);`

