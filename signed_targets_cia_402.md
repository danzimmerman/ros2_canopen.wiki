WIP in response to https://github.com/ros-industrial/ros2_canopen/issues/333 and some things I need to work on.

If you're using the `CiA402` driver you can use the `/motor1/target` service to set negative velocity targets.

This is handled by the `Motor402` class [here](https://github.com/ros-industrial/ros2_canopen/blob/master/canopen_402_driver/src/motor.cpp#L22) which ultimately calls the templated `ModeTargetHelper` `setTarget()` [here](https://github.com/ros-industrial/ros2_canopen/blob/eb219ebd9a8a3743a15c0f6d82356b9e1443e803/canopen_402_driver/include/canopen_402_driver/mode_target_helper.hpp#L35). (`selected_mode_` is a `ModeSharedPtr` declared [here](https://github.com/ros-industrial/ros2_canopen/blob/master/canopen_402_driver/include/canopen_402_driver/motor.hpp#L193) which is typedef'd shared pointer to a `Mode` [here](https://github.com/ros-industrial/ros2_canopen/blob/eb219ebd9a8a3743a15c0f6d82356b9e1443e803/canopen_402_driver/include/canopen_402_driver/mode.hpp#L45))

It's a little confusing how exactly the numeric data type of each mode gets passed to the `ModeSharedPtr` template type `T`, but I think it has something to do with the mode registrations [here](https://github.com/ros-industrial/ros2_canopen/blob/master/canopen_402_driver/include/canopen_402_driver/motor.hpp#L164) which I guess passes the target type to a new allocation of the type [here](https://github.com/ros-industrial/ros2_canopen/blob/eb219ebd9a8a3743a15c0f6d82356b9e1443e803/canopen_402_driver/include/canopen_402_driver/motor.hpp#L148).

But I did find some examples of explicitly passing in the datatype for the mode.

Profiled position mode [here](https://github.com/ros-industrial/ros2_canopen/blob/eb219ebd9a8a3743a15c0f6d82356b9e1443e803/canopen_402_driver/include/canopen_402_driver/profiled_position_mode.hpp#L28):

```C++
class ProfiledPositionMode : public ModeTargetHelper<int32_t>
{
  const uint16_t index = 0x607A;
  std::shared_ptr<LelyDriverBridge> driver;

  double last_target_;
  uint16_t sw_;

public:
  ... etc ...
```

and it looks like the rest of the mode implementations are simpler and just happen [here](https://github.com/ros-industrial/ros2_canopen/blob/eb219ebd9a8a3743a15c0f6d82356b9e1443e803/canopen_402_driver/include/canopen_402_driver/motor.hpp#L41C1-L57C28):

```c++
typedef ModeForwardHelper<MotorBase::Profiled_Velocity, int32_t, 0x60FF, 0, 0> ProfiledVelocityMode;
typedef ModeForwardHelper<MotorBase::Profiled_Torque, int16_t, 0x6071, 0, 0> ProfiledTorqueMode;
typedef ModeForwardHelper<MotorBase::Cyclic_Synchronous_Position, int32_t, 0x607A, 0, 0>
  CyclicSynchronousPositionMode;
typedef ModeForwardHelper<MotorBase::Cyclic_Synchronous_Velocity, int32_t, 0x60FF, 0, 0>
  CyclicSynchronousVelocityMode;
typedef ModeForwardHelper<MotorBase::Cyclic_Synchronous_Torque, int16_t, 0x6071, 0, 0>
  CyclicSynchronousTorqueMode;
typedef ModeForwardHelper<
  MotorBase::Velocity, int16_t, 0x6042, 0,
  (1 << Command402::CW_Operation_mode_specific0) | (1 << Command402::CW_Operation_mode_specific1) |
    (1 << Command402::CW_Operation_mode_specific2)>
  VelocityMode;
typedef ModeForwardHelper<
  MotorBase::Interpolated_Position, int32_t, 0x60C1, 0x01,
  (1 << Command402::CW_Operation_mode_specific0)>
  InterpolatedPositionMode;
```

It looks like `ModeForwardHelper` is simpler. It's [here](https://github.com/ros-industrial/ros2_canopen/blob/eb219ebd9a8a3743a15c0f6d82356b9e1443e803/canopen_402_driver/include/canopen_402_driver/mode_forward_helper.hpp#L29).

Looks like it leads to the `lely_driver_bridge` `sync_sdo_write_typed` [here](https://github.com/ros-industrial/ros2_canopen/blob/eb219ebd9a8a3743a15c0f6d82356b9e1443e803/canopen_base_driver/include/canopen_base_driver/lely_driver_bridge.hpp#L488).

Anyway