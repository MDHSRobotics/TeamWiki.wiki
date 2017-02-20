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