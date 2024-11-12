# Project - Allow Device Offsets in `bus.yml`

## Problem Statement

Currently the `ros2_canopen` `Cia402` driver allows custom scalings in `bus.yml`. For example. `scale_pos_from_dev` applies a custom scaling to the raw drive output position reading.

https://ros-industrial.github.io/ros2_canopen/manual/rolling/user-guide/cia402-driver.html#bus-configuration-parameters

This can be used to convert the CiA402 register values (position encoder counts, for example) to SI values or other convenient user values:

**Parameter** | **Type** | **Description**
-- | -- | --
scale_pos_to_dev | double | Scaling factor to convert from SI units to device units for position
scale_vel_to_dev | double | Scaling factor to convert from SI units to device units for velocity.
scale_pos_from_dev | double | Scaling factor to convert from device units to SI units for position.
scale_vel_from_dev | double | Scaling factor to convert from device units to SI units for velocity.
scale_eff_from_dev $^\dagger$ | double | Scaling factor to convert from device units to SI units for torque.

$^\dagger$ This is not in the docs, but comes from [upstream PR 316](https://github.com/ros-industrial/ros2_canopen/pull/316) which adds the `0x6077` CiA402 CANOpen register for actual torque.

If necessariy, measured velocities can be reversed easily with a negative `scale_vel_from_dev` and `scale_vel_to_dev`.

However, when using an **absolute** position encoder with a non-reversible direction (like a Renishaw RLS AksIM), it may report an angular position that increases in the wrong direction relative to some desired angle convention depending on how it is physically installed. 

This could be solved at the `bus.yml` level if there were an offset, so that we could apply the simple transformation (in degrees):

$$\large\theta_{user} = 360.0 -\theta_{device}$$

$\theta_{device}$ | $\theta_{user}$
-- | -- 
360 | 0
315 | 45
270 | 90
225 | 135
180 | 180
135 | 225
90 | 270
45 | 315
0 | 360

## Radians to Encoder Counts 
To convert from encoder counts $c_e$ to $\theta$ in radians we would have:

$$\large\theta = 2\pi - \alpha c_e$$

To convert back, we need:

$$\large\frac{\theta-2\pi}{-\alpha} = c_e = \frac{2\pi-\theta}{\alpha}$$

Assuming we implement:

`angle = scale_pos_from_dev * encoder_count + offset_pos_from_dev;`

and 

`encoder_count = scale_pos_to_dev * angle + offset_pos_to_dev`

We have, where $c_{fs}$ is full-scale encoder counts:

Setting | Value
-- | --
`scale_pos_from_dev` | $\large-\frac{2\pi}{c_{fs}}$
`offset_pos_from_dev` | $\large 2\pi$
`scale_pos_to_dev` | $\large-\frac{c_{fs}}{2\pi}$
`offset_pos_to_dev` | $\large c_{fs}$

## Desired Resolution

Implement `offset_pos_from_dev` and `offset_pos_to_dev` in the `Cia402` driver.

## Work in Progress

This will be implemented on https://github.com/danzimmerman/ros2_canopen/tree/dz/cia-402-device-offsets

## Notes

The class member `config_` is a `YAML::Node` declared in `canopen_core/include/canopen_core/node_interfaces/node_canopen_driver.hpp`. I'd expect it to just pick up new keys.