[Home](Home) / [Tutorials](Tutorials)

#Rebuilding the Tegra kernel to support CP201x driver
The Tegra TX1 does not come with the CP210x option enabled in the kernel.  This results in the RP Lidar A1 not being supported with the out of hte box Tegra TX1.  Fortunately, the kernel canbe rebuilt with this option turned on.  

At the time of writing this turorial, the current version of the Tegra was version 24.2.1.  The kernel can be downloaded from 
* [NVidia Download Center](https://developer.nvidia.com/embedded/downloads#?tx=$software,l4t-tx1)

