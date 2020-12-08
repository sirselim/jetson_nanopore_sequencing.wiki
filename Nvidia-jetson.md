## **Introducing the Nvidia Jetson embedded compute family**  
After my initial idea, it wasn't until a year or so later that things really started to align. One factor was my increased involvement with nanopore data and realising the advantages of GPUs, the other was finding out about the Nvidia Jetson family of single board computers. 

From Nvidia themselves:

> *"NVIDIA® Jetson™ systems provide the performance and power efficiency to run autonomous machines software, faster and with less power. Each is a complete System-on-Module (SOM), with CPU, GPU, PMIC, DRAM, and flash storage—saving development time and money. Jetson is also extensible. Just select the SOM that’s right for the application, and build the custom system around it to meet its specific needs."*  
> (source: [link](https://www.nvidia.com/en-us/autonomous-machines/embedded-systems/))

Knowing that these affordable but powerful (think Raspberry Pi on steroids) compute units were available, had Nvidia GPUs, and actually made up the 'heart' of the ONT MinIT (Jetson TX2), it was time to start exploring. There were a lot of bumps along the way (mainly due to the lack of ARM builds of various pieces of software), but long story short we are now at a point where MinKnow with live base calling works on the majority of the Jetson family. 

### Jetson Xavier AGX/NX specs

Here is a very quick overview of the 'compute' specs for each Xavier developer kit. Links to Nvidia provide much more detail.

#### Xavier AGX Dev Kit ([Nvidia link](https://developer.nvidia.com/embedded/jetson-agx-xavier-developer-kit))

|:information_source: there are now 2 Xavier AGX models, the orginal 16Gb version and the newer 32Gb version. The newer version appears to be the same price, so is presumably replacing the original model. |
|----------------------------|

* **GPU** 	NVIDIA Volta architecture with 512 NVIDIA CUDA® cores and 64 Tensor cores  
* **CPU** 	8-core ARM v8.2 64-bit CPU, 8MB L2 + 4MB L3  
* **Memory** 	16GB/32GB 256-Bit LPDDR4x | 137GB/s  
* **Storage** 	32GB eMMC 5.1 [also has m.2 NVMe slot of expanded SSD option]  
* **Size** 	105 mm x 105 mm x 65 mm  

#### Xavier NX Dev Kit ([Nvidia link](https://developer.nvidia.com/embedded/jetson-xavier-nx-devkit))

* **GPU** 	NVIDIA Volta architecture with 384 NVIDIA CUDA® cores and 48 Tensor cores  
* **CPU** 	6-core NVIDIA Carmel ARM®v8.2 64-bit CPU 6 MB L2 + 4 MB L3  
* **Memory** 	8 GB 128-bit LPDDR4x @ 51.2GB/s  
* **Storage** 	microSD (not included) [also has m.2 NVMe slot of expanded SSD option]  
* **Size** 	103 mm x 90.5 mm x 34.66 mm 