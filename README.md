# Zebrafish-inspired propulsion

Could the timing of a zebrafish’s neural activity guide a motor underwater? We used recorded synaptic events to vary the speed of a submersible’s motor, simulated water flow around the hull and 3D printed the design.

[**IEEE paper**](https://doi.org/10.1109/UT61067.2025.10947443) · [Project walkthrough](https://dobromiriiliev.github.io/#project-zebrafish) · [Poster](poster/build/Main.pdf) · [Lab notebook](logbook/build/main.pdf)

[![A schematic of the hull beside 15 paired propulsion measurements. The modified design used less energy than the control in every listed trial.](docs/visuals/propulsion.svg)](poster/img/Propulsion_Model_Table.png)

Each line pairs the two readings from one trial in the [propulsion table](poster/img/Propulsion_Model_Table.png). The modified design used less energy in **all 15 listed trials**. The figure uses the individual readings and the [poster’s units](poster/img/Propulsion_Model_Benchmark.png). The hull at left is a sketch. The CAD model appears below.

## From neural activity to motor speed

We grouped synaptic events by the time they occurred. A Naive Bayes model in MATLAB described their timing, and we used the number of events in a time interval to vary motor speed. One limitation of the model is that it leaves out intervals with no recorded events.

The Raspberry Pi and Arduino Uno handled motor control. An INA219 sensor provided electrical readings for the propulsion tests. The [control diagram](logbook/media/image38.png) shows how the model connects to the hardware.

## Designing the hull

We used MATLAB to study water flow around the hull before printing it. The hull and the motor controller address different questions, so we recorded their benchmarks separately.

| Hull geometry | Motor control |
| --- | --- |
| [![Original CAD view of the hull and reference planes.](logbook/media/image30.png)](logbook/media/image30.png) | [![Propulsion measurements for the control and modified designs by trial.](poster/img/Propulsion_Model_Benchmark.png)](poster/img/Propulsion_Model_Benchmark.png) |
| [Hull benchmark](poster/img/Topological_Model_Benchmark.png) · [Trial data](poster/img/Topological_Model_Table.png) | [Circuit](logbook/media/image24.png) · [Arduino wiring](logbook/media/image29.png) |

## Research archive

The [project paper](paper/Paper.pdf) and [logbook](logbook/build/main.pdf) document the experiments. The later IEEE Underwater Technology paper is [*A Novel Underwater Biomimetic Propulsion System Derived from Zebrafish Neurological Analysis*](https://doi.org/10.1109/UT61067.2025.10947443).

The [synaptic model](analysis/SynapticModel.ipynb), [hull code](analysis/TopologicalModel.py) and [ROS controller sketch](analysis/ROS.py) preserve parts of the prototype. The ROS file still contains a placeholder message package and expects a local data source. Reproducing the hardware experiment requires the original setup.

## Team

[Dobromir Iliev](https://github.com/dobromiriiliev) · [Ricardo Guardado](https://github.com/RicardoG2005) · [Anish Goyal](https://github.com/anishgoyal1108)

Our project placed second in Robotics and Intelligent Machines at the Georgia Science and Engineering Fair. We thank the Tuan Bui lab for providing the synaptic data and our mentors for supporting the work.

[GPL-3.0 license](LICENSE) · [Research portfolio](https://dobromiriiliev.github.io/#research)
