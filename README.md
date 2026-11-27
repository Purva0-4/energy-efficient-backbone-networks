# Energy-Efficient Backbone Networks

A research and simulation project on cutting the energy used by wired backbone networks by putting routers to sleep when traffic is low. I reviewed published research on how router energy use is measured and reduced, then tested sleep strategies in a NetSim simulation.

Individual final year coursework for COMP1665 Advanced Networks at the University of Greenwich (March 2026).

📄 **[Read the full report (PDF)](Energy-Efficient-Backbone-Networks-Report.pdf)**

## The problem

Backbone networks run around the clock, and their routers and switches use a large share of their maximum power even when traffic is low. Research suggests many devices draw 80 to 90% of peak power at low loads. That wastes energy, raises operating costs and adds to environmental impact.

## Research review

- **Measuring router energy:** models that split a router's power into idle power, energy per packet processed and energy per byte forwarded give more accurate estimates than measuring the whole device. Measurements of router interfaces show that power rises with link utilisation, packet processing and packet size.
- **Network design:** in IP over optical backbones, router ports use the most energy. Optical bypass lets traffic skip processing at intermediate routers, which saves energy but makes the network harder to manage.
- **Energy-aware routing:** moving traffic onto fewer links and routers lets the unused ones go into low-power or sleep mode. The trade-off is that concentrating traffic too much can increase delay and congestion.

## Simulation

I built a backbone network in **NetSim** with **OSPF** routing: 12 core routers in a partial mesh with redundant links, 6 end nodes, and 3 constant bit rate (CBR) traffic flows between them.

![NetSim topology](images/netsim-topology.png)

I compared three scenarios:

| Scenario | Setup |
|---|---|
| 1. Baseline | All routers active the whole time |
| 2. Smart sleeping 1 | A moderate strategy that put routers 10 and 11 into sleep mode |
| 3. Smart sleeping 2 | A more aggressive sleep strategy |

NetSim can't measure energy for wired devices, so I estimated it with an **energy-proportional model**. Each router's energy depends on the time it spends idle or asleep and on the packets it sends and receives:

```
E = P_idle × T_idle + P_sleep × T_sleep + Σ P_receive(z) × N_receive(z) + Σ P_transmit(z) × N_transmit(z)
```

I compared latency over time for each scenario alongside total energy use.

## Results

![Energy consumption across the three scenarios](images/energy-comparison.png)

- **Scenario 1 used the most energy**, because every router stayed active. Its energy use stayed flat at about 1,750 units throughout.
- **Scenario 2 saved a noticeable amount of energy** with only a small effect on performance. Once the routers settled, it ran at about 1,450 to 1,500, roughly 15% below the baseline.
- **Scenario 3 used the least energy**, at about 1,300 to 1,350, roughly 24% below the baseline. The extra saving over Scenario 2 was moderate, and the more aggressive approach risks higher latency and more complex routing.
- Both sleep scenarios show a spike at the start of the simulation before settling below the baseline.

Sleeping routers clearly saves energy, but each extra saving costs more performance, so a network needs a balance between efficiency and service quality.

### Latency over time

| Scenario 1: baseline | Scenario 2: smart sleeping 1 | Scenario 3: smart sleeping 2 |
|---|---|---|
| ![Latency scenario 1](images/latency-scenario-1.png) | ![Latency scenario 2](images/latency-scenario-2.png) | ![Latency scenario 3](images/latency-scenario-3.png) |

## Future work

Adaptive energy-aware routing that reacts to live traffic, and testing with more realistic traffic patterns.

## Skills

Network simulation (NetSim), OSPF, backbone network design, energy modelling, performance analysis (latency), academic research and technical writing.

## Key references

- Ahn, J. and Park, H-S. (2014) 'Measurement and modeling the power consumption of router interface', *ICACT*, IEEE.
- Galán-Jiménez, J. and Gazo-Cervero, A. (2013) 'ELEE: Energy levels-energy efficiency tradeoff in wired communication networks', *IEEE Communications Letters*, 17(1).
- Ramanujam, K. and Talbatulla, S. (2012) 'Greening the IP over optical backbone network', *ICOE*, IEEE.
- Swain, A.R., Hansdah, R.C. and Chouhan, V.K. (2010) 'An energy aware routing protocol with sleep scheduling for wireless sensor networks', *IEEE AINA*.
- Zhang, Y. et al. (2010) 'Energy efficiency in telecom optical networks', *IEEE Communications Surveys & Tutorials*, 12(4).
