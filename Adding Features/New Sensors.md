# Convention
Some commonalities are required for every sensor. Refer to implemented Sensors (such as `MotionCapture`) if things are unclear.

### srl::State
Your sensor must contain a public `srl::State` object which can be read by the `StateEstimator`. This object can be loaded from `SoftTrunk_common.h`

### Self updating
Your sensor must have a thread in which it independently calculates state and updates its internal state accordingly.

### Constructor
Your sensor's constructor must take a `SoftTrunkParameters` object to be able to verify states to be correct. Upon initialization, ensure it is finalized:
```cpp
assert(st_params_.is_finalized());

```
### Destructor
Upon destruction, your sensor must stop all loops and join all threads so it can terminate correctly.

# I want to add a new sensor, how do I do that?

First, we'll need to do some management stuff to ensure you can write it correctly.

## Locations
Put your header file in `include/3d-soft-trunk/Sensors/`
Put your implementation file in `src/Sensors`

## CMake
So that the project will take your new sensor into account, you'll have to edit the main CMake file.
It is called `CMakeLists.txt` and is in the main directory.

Add a new library for your sensor and link dependencies (around line 70):
Recommended link libraries are Eigen, Boost, fmt, and yaml-cpp. 
```
add_library(YourSensor SHARED src/Sensors/YourSensor.cpp)
target_link_libraries(YourSensor ${Boost_LIBRARIES} ${EIGEN3_LIBRARIES} fmt yaml-cpp YourSensorDependency1 YourSensorDependency2)
```
Then, add your sensor to the `StateEstimator` as a link library by editing the respective line:
```
target_link_libraries(StateEstimator BendLabs MotionCapture YourSensor)
```

## SoftTrunk_common.h
This header file contains the `SoftTrunkParameters` definition, which you'll want to edit to account for your new sensor.
Add your sensor to the `enum class SensorType` and edit the `SoftTrunkParameters::write_yaml` and `SoftTrunkParameters::load_yaml` functions to read/write your sensor.

## StateEstimator.h
Now you can update the `StateEstimator` header: include your sensor's header:
```cpp
#include "3d-soft-trunk/Sensors/YourSensor.h"
```
and add an object for your sensor in the class:
```cpp
std::unique_ptr<YourSensor> yoursensor_;
```

## StateEstimator.cpp
Now, add an initialization of your sensor's pointer to the `StateEstimator` constructor by adding it to the switch on line 12 of `StateEstimator.cpp`.
Simply add a new case to the switch, and initialize your sensor:
```cpp
yoursensor_ = std::make_unique<YourSensor>(st_params_);
```
You'll also need to update the `StateEstimator::get_states` method. Similarily, add a new case to the switch and read in your sensor's state:
```cpp
all_states[i] = yoursensor_->state;
```
