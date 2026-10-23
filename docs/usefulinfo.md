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

Step 4 Autonomous
First driver takes lead, others autonomous
Vehicles wirelessly connected to each other and to cooperating control system
Simultaneous braking
Distance: approx. 10 metres
