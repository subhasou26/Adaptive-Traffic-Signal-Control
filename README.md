# SUMO Traffic Simulator Tutorial

A comprehensive tutorial project demonstrating traffic simulation and adaptive traffic signal control using SUMO (Simulation of Urban Mobility) and Python's TraCI interface. This repository explores various approaches from basic vehicle monitoring to advanced reinforcement learning for intelligent traffic management.

## 🚦 Project Overview

This tutorial series demonstrates progressively complex traffic simulation scenarios, including:
- Basic vehicle monitoring and control
- Traffic light management for emergency vehicles
- Reinforcement learning approaches for adaptive traffic signal control
- Connected and autonomous vehicle (CAV) simulations

## 📋 Prerequisites

### Required Software
- **SUMO** (Simulation of Urban Mobility) - Latest version
- **Python 3.7+**
- **SUMO_HOME** environment variable properly configured

### Python Dependencies
```bash
pip install numpy matplotlib tensorflow keras
```

### SUMO Installation
1. Download and install SUMO from [Eclipse SUMO](https://eclipse.org/sumo/)
2. Set the `SUMO_HOME` environment variable to your SUMO installation directory
3. Ensure SUMO tools are accessible in your system PATH

## 📁 Project Structure

```
├── Traci1.py          # Basic vehicle speed monitoring
├── Traci2.py          # Vehicle position and movement control
├── Traci3.py          # Network analysis using SUMOLib
├── Traci4.py          # Emergency vehicle traffic light preemption
├── traci5.FT.py       # Fixed-time traffic signal control with RL setup
├── traci6.QL.py       # Q-Learning for adaptive traffic signal control
├── traci7.DQL.py      # Deep Q-Learning for traffic signal optimization
└── traci8.CAVs.py     # Connected and Autonomous Vehicles simulation
```

## 🚀 Getting Started

### 1. Environment Setup
Ensure your SUMO_HOME environment variable is set:
```bash
# Windows
set SUMO_HOME=C:\Program Files\Eclipse\Sumo

# Linux/Mac
export SUMO_HOME=/usr/local/sumo
```

### 2. Running the Tutorials

Each Python file represents a different tutorial level. Run them in order for a progressive learning experience:

#### Basic Vehicle Monitoring (Traci1.py)
```bash
python Traci1.py
```
- Monitors vehicle speed in real-time
- Demonstrates basic TraCI connection setup

#### Vehicle Movement Control (Traci2.py)
```bash
python Traci2.py
```
- Controls vehicle position and movement
- Shows how to manipulate vehicle trajectories

#### Network Analysis (Traci3.py)
```bash
python Traci3.py
```
- Analyzes network properties using SUMOLib
- Calculates average speeds across network edges

#### Emergency Vehicle Priority (Traci4.py)
```bash
python Traci4.py
```
- Implements traffic light preemption for emergency vehicles
- Demonstrates intelligent traffic signal control

#### Fixed-Time Control with RL Setup (traci5.FT.py)
```bash
python traci5.FT.py
```
- Sets up reinforcement learning environment
- Implements fixed-time traffic signal control as baseline

#### Q-Learning Traffic Control (traci6.QL.py)
```bash
python traci6.QL.py
```
- Implements Q-Learning algorithm for adaptive signal control
- Learns optimal traffic signal timing policies

#### Deep Q-Learning Optimization (traci7.DQL.py)
```bash
python traci7.DQL.py
```
- Uses deep neural networks for traffic signal control
- Handles complex state spaces with deep reinforcement learning

#### Connected Autonomous Vehicles (traci8.CAVs.py)
```bash
python traci8.CAVs.py
```
- Simulates connected and autonomous vehicles
- Analyzes travel time improvements

## 🧠 Reinforcement Learning Features

### State Space
The RL implementations use:
- Queue lengths from traffic detectors
- Current traffic signal phase
- Vehicle counts and speeds

### Action Space
- Traffic signal phase selection
- Phase duration optimization

### Reward Function
- Minimizes total waiting time
- Reduces queue lengths
- Optimizes traffic flow

### Algorithms Implemented
1. **Q-Learning**: Tabular reinforcement learning approach
2. **Deep Q-Network (DQN)**: Neural network-based Q-learning
3. **Fixed-Time Control**: Baseline comparison method

## 📊 Configuration Files

The project uses several SUMO configuration files:
- `Traci.sumocfg` - Basic simulation configuration
- `RL.sumocfg` - Reinforcement learning simulation setup
- `CAVs.sumocfg` - Connected autonomous vehicle scenarios
- `Test1.sumocfg` - Emergency vehicle testing

## 🔧 Customization

### Modifying Traffic Scenarios
1. Edit the `.sumocfg` files to change simulation parameters
2. Adjust network files to modify road layouts
3. Modify vehicle routes and types in route files

### Tuning RL Parameters
Key parameters in RL scripts:
```python
TOTAL_STEPS = 10000      # Training duration
EPSILON = 0.9            # Exploration rate
LEARNING_RATE = 0.1      # Learning rate
DISCOUNT_FACTOR = 0.95   # Future reward discount
```

### Adding New Scenarios
1. Create new `.sumocfg` configuration file
2. Develop corresponding network and route files
3. Implement Python script following the established pattern

## 📈 Performance Metrics

The simulations track various metrics:
- **Average waiting time** per vehicle
- **Queue lengths** at intersections
- **Travel times** across the network
- **Throughput** (vehicles per hour)
- **Fuel consumption** and emissions

## 🤝 Contributing

Contributions are welcome! Areas for improvement:
- Additional RL algorithms (A3C, PPO)
- Multi-agent traffic control
- Real-world network integration
- Advanced CAV coordination strategies

## 📚 Learning Objectives

By completing this tutorial series, you will learn:
1. SUMO simulation environment setup and configuration
2. TraCI API for traffic simulation control
3. Basic traffic signal control algorithms
4. Reinforcement learning applications in transportation
5. Connected and autonomous vehicle concepts
6. Performance evaluation of traffic control strategies

## 🔍 Troubleshooting

### Common Issues
1. **SUMO_HOME not set**: Ensure environment variable points to SUMO installation
2. **Import errors**: Install required Python packages
3. **Configuration file not found**: Ensure .sumocfg files are in the correct directory
4. **Simulation won't start**: Check SUMO GUI availability and display settings

### Debug Mode
Add `--verbose` flag to SUMO configuration for detailed logging:
```python
Sumo_config = [
    'sumo-gui',
    '-c', 'your_config.sumocfg',
    '--verbose'
]
```

## 📄 License

This project is open source and available under the MIT License.

## 🙏 Acknowledgments

- Eclipse SUMO development team
- Traffic simulation research community
- Reinforcement learning in transportation research

## 📞 Support

For questions and support:
- Check SUMO documentation: [SUMO Documentation](https://sumo.dlr.de/docs/)
- Review TraCI API reference: [TraCI Commands](https://sumo.dlr.de/docs/TraCI.html)

---

**Happy Simulating! 🚗💨**
