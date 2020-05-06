# RBDL for Perls2

## Why do we need RBDL?
RBDL or rigid body dynamics library is more widely used as a tested and verified dynamics library for many simulators. Mujoco, SAI2 all use RBDL for dynamics calculations. For perls2, our use is limited to extracting the joint-space inertia matrix for our robot, as the one provided by pybullet is incorrect. See this forum post explaining the [issue](https://pybullet.org/Bullet/phpBB3/viewtopic.php?f=24&t=12936)

## How do I install RBDL?
Follow the instructions here. 
