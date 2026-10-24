# Truck Platooning
link from presentation - https://www.labroots.com/trending/chemistry-and-physics/7405/band-semi-trailerstruck-platooning

## Peloton
- [You-tube video 1](https://www.youtube.com/watch?v=827BKbqu9b4)
- [You-tube video 2](https://www.youtube.com/watch?v=VDTtatx6xLY)
- [Peloton company webpage](https://peloton-tech.com/)
- [Peloton hardware info 1](https://peloton-tech.com/platoon-pro/hardware/)
- [Peloton hardware info 2](https://peloton-tech.com/peloton-platooning-solution-headed-to-cooper-hewitt-smithsonian-design-museum/)
- [Omnitracs company webpage](https://www.omnitracs.com/)
- [article 1](https://www.gpsworld.com/omnitracs-partners-with-peloton-on-driver-assistive-truck-platooning/)

## Scania
- [You-tube video 1](https://www.youtube.com/watch?v=lpuwG4A56r0)
- [You-tube video 2](https://www.youtube.com/watch?v=n0SXO_hzYDY)
- [Scania project webpage](https://www.scania.com/group/en/home/newsroom/news/2018/automated-platooning-step-by-step.html)
- [article 2](https://www.ttnews.com/articles/developers-seek-advance-truck-platooning-through-higher-automation-global-demonstrations)

### The four steps to autonomous platooning 

Step 1 Manual driving
Driver in each vehicle
Distance: approx. 40 metres

Step 2 Connected vehicles
Driver in each vehicle
Vehicles wirelessly connected to each other and to cooperating control system
Simultaneous braking
Distance: approx. 20 metres

Step 3 Semi-autonomous
First driver takes lead, others can rest or sleep
Vehicles wirelessly connected to each other and to cooperating control system
Simultaneous braking
Distance: approx. 10 metres

Step 4 Autonomous
First driver takes lead, others autonomous
Vehicles wirelessly connected to each other and to cooperating control system
Simultaneous braking
Distance: approx. 10 metres

---

## update 24.10.2026 - Useful research materials
### 1. Truck Platooning and Emergency Braking
1. **[Development of Truck Platooning System Including Emergency Braking Function (2023)](https://saemobilus.sae.org/papers/development-truck-platooning-system-including-emergency-braking-function-vehicle-loop-vil-testing-2023-01-0571)**  
   Development and testing of a truck platooning system with coordinated emergency braking and Vehicle-in-the-Loop (VIL) testing.

2. **[ENSEMBLE – Functional Specification for Multi-Brand Truck Platooning (2022)](https://publications.tno.nl/publication/34640520/7W6Wtu/mascalchi-2022-final.pdf)**  
   Technical requirements and specifications for interoperable truck platooning, including vehicle coordination, safety, and platooning functions.


3. **[Cooperative Adaptive Cruise Control System Identification in Multi-Brand Truck Platooning (2026)](https://link.springer.com/article/10.1007/s13177-025-00604-7)**  
    Analysis and modeling of CACC systems from different truck manufacturers, focusing on platoon stability, braking response, and improved coordination during emergency braking.

4. **[Evaluating Traffic Efficiency and Safety by Varying Truck Platoon Characteristics in a Critical Traffic Situation (2020)](https://journals.sagepub.com/doi/10.1177/0361198120935443)**  
    Simulation-based evaluation of how platoon size, following distance, speed, and merging maneuvers affect traffic efficiency and safety under critical traffic conditions.


## 2. Brake Performance Monitoring
5. **[Real-Time Dynamic Brake Assessment for Heavy Commercial Vehicle Safety (2020)](https://saemobilus.sae.org/papers/real-time-dynamic-brake-assessment-heavy-commercial-vehicle-safety-2020-01-1646)**  
   Methods for evaluating truck braking performance during normal driving to identify reduced braking capability.

6. **[Real-Time Dynamic Brake Assessment – Proof of Concept (2011)](https://www.ornl.gov/publications/real-time-dynamic-brake-assessment-proof-of-concept-final-report/)**  
   Research on estimating braking performance using vehicle operating data without dedicated laboratory testing.

7. **[A Review of Brake Performance Monitoring Systems (2025)](https://www.trl.co.uk/uploads/trl/documents/PPR2075-Brake-Performance-Monitoring-Systems.pdf)**  
   Review of existing electronic brake monitoring systems, their capabilities, limitations, and potential applications in automated vehicles.

8. **[Application of a Heavy Vehicle Brake Condition Monitoring System (2002)](https://depts.washington.edu/trac/bulkdisk/pdf/Heavy_Vehicle_Brake_Monitor_System.pdf)**  
   On-board monitoring of air brake condition using brake pressure, deceleration, and pressure response time to detect brake deterioration.

## 3. Tire-Road Friction and Braking Dynamics
9. **[Tire-Road Interaction: A Comprehensive Review (2025)](https://www.mdpi.com/2075-1702/13/11/1005)**  
   Overview of tire-road friction and how road conditions, tire wear, temperature, load, and other factors affect vehicle grip and braking.

10. **[Estimation of Road Frictional Force and Wheel Slip for ABS Control (2019)](https://discovery.ucl.ac.uk/id/eprint/10059709/)**  
   Methods for estimating road friction and wheel slip using vehicle dynamics and sliding-mode observers to improve ABS control.

11. **[Tyre-Road Friction Estimation Based on Braking Force Distribution (2019)](https://journals.sagepub.com/doi/10.1177/0954407018765277)**  
   An algorithm for estimating the tire-road friction coefficient during braking using deceleration, wheel speeds, and braking force distribution.

## 4. Aerodynamics and Fuel Efficiency
12. **[Influences on Energy Savings of Heavy Trucks Using Cooperative Adaptive Cruise Control](https://tc.canada.ca/en/programs/ecotechnology-vehicles-program/technical-papers/influences-energy-savings-heavy-trucks-using-cooperative-adaptive-cruise-control)**  
    Experimental study of fuel savings in truck platoons at different following distances, including the effects of aerodynamics and traffic conditions.

---
## 5G NR-V2X 
| Feature / characteristic | Description | Relevance to our truck platooning project |
|---|---|---|
| **Direct communication (PC5)** | Trucks exchange messages directly without routing them through a base station or cloud server. | Supports direct exchange of vehicle status and coordination messages. |
| **Unicast** | Sends messages to one specific receiver. | Suitable for joining requests, individual responses, and communication with a specific truck. |
| **Groupcast** | Sends messages to a defined group of receivers. | Suitable for sharing information within the platoon. |
| **Broadcast** | Sends messages to nearby compatible receivers. | Supports general awareness messages beyond the platoon. |
| **HARQ feedback** | Supports reception feedback and feedback-based retransmissions for unicast and groupcast. | Improves the probability of successful reception, although retransmissions add delay. |
| **Flexible resource allocation** | Supports both periodic and event-driven traffic. | Accommodates regular speed and acceleration updates as well as sudden braking warnings. |
| **Quality of Service (QoS)** | Supports different communication requirements for different data flows. | Allows urgent warnings and routine updates to receive different treatment. |
| **Operation without cellular coverage** | Mode 2 allows trucks to select transmission resources autonomously. | Enables direct communication outside mobile network coverage. |
| **Latency and reliability** | Provides mechanisms for demanding V2X applications; actual performance depends on configuration and radio conditions. | Suitable for cooperative platooning, while still requiring timeout detection and fallback behaviour. |

**Selection rationale:** We selected 5G NR-V2X because it combines direct communication, individual and group messaging, and feedback-based retransmissions. These capabilities support the communication needs of our truck platooning system.

