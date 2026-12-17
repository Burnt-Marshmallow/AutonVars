# AutonVars

v1.0\
2026-12-17

Vex PROS utility that provides the ability to edit autonomous routines from the controller during program execution without recompiling (assuming you have a route already set). Intended for autonomous testing purposes only

# Quick Start

0. Download `autonvars.hpp` and include it in your project's `include` folder

1. Include file in main.h (include above any other includes to prevent variable undefined errors)
```cpp
#include "autonvars.hpp"
```

2. Initialize the controller and button bindings if needed (see ButtonConfig documentation for defaults) in any initilization function:
```cpp
autonvars::Config::initialize(controller_name, {...})
```

3. Declare and populate an AutonDictionary

In autons.hpp (or in any global scope):
```cpp
extern autonvars::AutonDictionary<double> AUTO_VARS;
```

In autons.cpp (see AutonDictionary constructor for syntax):
```cpp
autonvars::AutonDictionary<double> AUTO_VARS({
    {"move1", 10},
    {"wait_ms", 1000, 100},
    {"move2", 20, 0.1, false},
});
```

4. Add variables to an autonomous routine
```cpp
drive_forward(AUTO_VARS["move1"], 50);
pros::delay(AUTO_VARS["wait_ms"]);
drive_forward(AUTO_VARS["move2"], 50);
```

4.5. Implement a way to trigger an autonomous routine with the controller (repeatedly) if it does not already exist

5. Add update functions in the main control loop:
```cpp
while (true) {
    ...
    AUTON_VARS.update();
    AUTON_VARS.print_selected(0);
    ...
} 
```

6. Run code and test (see ButtonConfig documentation for controls)\
**Run auto --> Look at variables on brain screen --> Update variables --> Run Auto again --> Repeat**
