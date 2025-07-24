# MATLAB Physics Simulation Framework

Welcome to the MATLAB Physics Simulation Framework wiki! This project provides a comprehensive environment for physics simulations, Simulink modeling, and scientific computing with MATLAB.

## 🚀 Quick Start

```bash
# Clone the repository
git clone https://github.com/murr2k/matlab-app-dev.git
cd matlab-app-dev

# Run MATLAB and execute startup script
matlab -batch "startup"

# Run tests
matlab -batch "buildtool test"

# Generate documentation
matlab -batch "addpath('examples'); generate_docs"
```

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Installation](#installation)
- [Usage Examples](#usage-examples)
- [CI/CD Pipeline](#cicd-pipeline)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [License](#license)

## Overview

This MATLAB framework provides ready-to-use implementations of common physics simulations, including:
- **Pendulum Dynamics**: Linear and nonlinear pendulum motion analysis
- **Particle Dynamics**: 2D particle motion under various force fields
- **Wave Propagation**: 1D wave equation solver with customizable boundary conditions
- **Mass-Spring-Damper**: Simulink model for mechanical system analysis

## Features

### 🔬 Physics Simulations
- **Pendulum Simulator**
  - Linear approximation for small angles
  - Full nonlinear dynamics
  - Energy conservation tracking
  - Phase space visualization

- **Particle Dynamics**
  - 2D motion under arbitrary force fields
  - Support for gravitational, electric, and custom forces
  - Trajectory visualization
  - Energy and momentum tracking

- **Wave Equation Solver**
  - 1D wave propagation
  - Customizable boundary conditions (fixed, free, periodic)
  - Initial condition specification
  - Animated visualization

### 🔧 Engineering Tools
- **Simulink Models**
  - Mass-spring-damper system
  - PID controller integration
  - Real-time parameter tuning
  - System response analysis

### 🛠️ Development Features
- **Comprehensive Test Suite**
  - Unit tests for all simulations
  - Integration tests
  - Performance benchmarks
  - Code coverage reporting

- **Build System**
  - MATLAB buildfile for task automation
  - Automated testing
  - Code quality checks
  - Package generation

- **CI/CD Pipeline**
  - GitHub Actions integration
  - Automated testing on push
  - Documentation generation
  - GitHub Pages deployment

## Project Structure

```
matlab-app-dev/
├── src/                      # Source code
│   ├── simulations/         # Physics simulation implementations
│   │   ├── PendulumSimulator.m
│   │   ├── ParticleDynamics.m
│   │   └── WaveEquationSolver.m
│   ├── utils/              # Utility functions
│   │   ├── validateSimulationInput.m
│   │   ├── generateReport.m
│   │   └── plotEnergy.m
│   └── +mathutils/         # MATLAB package
│       ├── rk4.m           # Runge-Kutta solver
│       └── derivatives.m   # Numerical derivatives
├── tests/                  # Test suite
│   ├── unit/              # Unit tests
│   ├── integration/       # Integration tests
│   └── performance/       # Performance benchmarks
├── examples/              # Example scripts and demos
│   ├── demo_pendulum.m
│   ├── demo_particle.m
│   ├── demo_wave.m
│   └── generate_docs.m
├── models/                # Simulink models
│   └── mass_spring_damper.slx
├── docs/                  # Documentation
├── buildfile.m           # MATLAB build configuration
├── startup.m             # Project initialization
└── .github/
    └── workflows/        # CI/CD configuration
        └── matlab-ci.yml
```

## Installation

### Prerequisites
- MATLAB R2023b or later
- Simulink (for mechanical system models)
- Image Processing Toolbox (optional, for advanced visualizations)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/murr2k/matlab-app-dev.git
   cd matlab-app-dev
   ```

2. **Initialize the project**
   ```matlab
   startup  % This adds all necessary paths
   ```

3. **Run tests to verify installation**
   ```matlab
   buildtool test
   ```

## Usage Examples

### Pendulum Simulation
```matlab
% Create and run a pendulum simulation
sim = PendulumSimulator('Length', 1.0, 'InitialAngle', pi/6);
[t, theta, omega] = sim.simulate('TimeSpan', [0 10]);
sim.plotResults(t, theta, omega);
```

### Particle Dynamics
```matlab
% Simulate a particle in a gravitational field
particle = ParticleDynamics();
particle.mass = 1.0;
particle.setInitialConditions([0; 10], [5; 0]);  % position, velocity
particle.setForceFunction(@(t,r,v) [0; -9.81]);  % gravity
[t, trajectory] = particle.simulate('TimeSpan', [0 5]);
particle.plotTrajectory(trajectory);
```

### Wave Propagation
```matlab
% Solve the 1D wave equation
solver = WaveEquationSolver('Length', 10, 'WaveSpeed', 1.0);
solver.setInitialConditions(@(x) sin(pi*x/10), @(x) 0);
solver.setBoundaryConditions('fixed', 'fixed');
[t, x, u] = solver.solve('TimeSpan', [0 20]);
solver.animate(t, x, u);
```

## CI/CD Pipeline

The project uses GitHub Actions for continuous integration and deployment:

### Workflow Stages
1. **Testing** (`test` job)
   - Runs all unit and integration tests
   - Generates test reports
   - Calculates code coverage

2. **Code Quality** (`code-quality` job)
   - Runs MATLAB Code Analyzer
   - Checks for coding standard violations
   - Identifies potential issues

3. **Documentation** (`deploy-docs` job)
   - Generates HTML documentation
   - Creates example plots
   - Deploys to GitHub Pages

### Build Commands
```bash
# Run tests
matlab -batch "buildtool test"

# Check code quality
matlab -batch "buildtool check"

# Generate package
matlab -batch "buildtool package"

# Create release
matlab -batch "buildtool release"
```

## Documentation

### Online Documentation
Visit our [GitHub Pages site](https://murr2k.github.io/matlab-app-dev/) for:
- Interactive examples
- API reference
- Tutorial guides
- Performance benchmarks

### Generating Documentation Locally
```matlab
% Add examples to path
addpath('examples');

% Generate documentation
generate_docs;

% Open in browser
web('docs/html/index.html');
```

## Contributing

We welcome contributions! Please follow these guidelines:

### Development Workflow
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Make your changes
4. Run tests (`buildtool test`)
5. Commit your changes (`git commit -m 'Add amazing feature'`)
6. Push to the branch (`git push origin feature/amazing-feature`)
7. Open a Pull Request

### Coding Standards
- Follow MATLAB coding best practices
- Add unit tests for new features
- Update documentation
- Ensure all tests pass
- Maintain code coverage above 80%

### Adding New Simulations
1. Create new class in `src/simulations/`
2. Implement required methods
3. Add unit tests in `tests/unit/`
4. Create demo script in `examples/`
5. Update documentation

## MATLAB Drive Integration

The project can integrate with MATLAB Drive for cloud storage and collaboration:

### Access Paths
- **Windows**: `C:\Users\[username]\MATLAB Drive`
- **Linux/WSL**: `~/matlab-cloud`

### Available Resources
- Semiprime generation algorithms
- FileExchange packages for magnetic field calculations
- Additional utility functions

## Troubleshooting

### Common Issues

**Issue**: Tests fail with "function not found" errors
- **Solution**: Run `startup.m` to ensure all paths are added

**Issue**: Plots don't appear in CI environment
- **Solution**: CI uses virtual display (Xvfb) for headless plotting

**Issue**: Documentation shows literal `\n` characters
- **Solution**: HTML generation uses `sprintf()` to process escape sequences

**Issue**: Deprecated function warnings
- **Solution**: Project updated for R2023b+ compatibility (e.g., `clim` vs `caxis`)

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- MATLAB Actions team for CI/CD tools
- MathWorks FileExchange community
- Contributors and testers

---

## Quick Links

- 📚 [API Documentation](https://murr2k.github.io/matlab-app-dev/)
- 🐛 [Issue Tracker](https://github.com/murr2k/matlab-app-dev/issues)
- 💬 [Discussions](https://github.com/murr2k/matlab-app-dev/discussions)
- 📈 [GitHub Actions](https://github.com/murr2k/matlab-app-dev/actions)

## Recent Updates

- ✅ Fixed HTML rendering in documentation
- ✅ Updated deprecated MATLAB functions for R2023b
- ✅ Improved CI/CD pipeline with headless plotting support
- ✅ Added comprehensive test coverage reporting
- ✅ Deployed interactive documentation to GitHub Pages

---

*Last updated: July 2024*