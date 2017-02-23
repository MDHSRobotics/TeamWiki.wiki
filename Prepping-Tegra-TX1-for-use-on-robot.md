[Home](Home) / [References](References)

#Prepping Tegra TX1 for use on robot

Based on online research, it appears that the Tegra TX1 dev board is sensitive to power fluctuations that normally occur on a robot.  See references below:

* [Chief Delphi thread from season 2016 describing teams having issues and how they resolved it](https://www.chiefdelphi.com/forums/showthread.php?t=141133&page=3).  See posts #43 - #45
* [NVidia recommended fix](https://devtalk.nvidia.com/default/topic/916141/jetson-tx1/couple-questions-about-power/post/4826785/post/4824595/#4824595) referenced in the above post.  See post #8

###Fix description:
From the NVidia fix recommendation:
* The sensitivity of the circuit can be reduced by adding a 4.7uF 35v ceramic cap in parallel with R105 and change C49 (0603) to 1uF 25v or greater.