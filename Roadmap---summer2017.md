- [**done**] Cartesian Planning Visualization Demo (in Rviz), **June/7/17**, commit [5dfce15](https://github.com/yijiangh/framefab_mpp/commit/5dfce151e6c49d4ea4917d0f18ccdd0f07ef0fba)

***

- [**In Progress**] PostProcessor Plan + Code (**1 week, June/8 - June/17**)
  - PostProcessor Test (with only cartestian planning) on real robot (included)
  - Robot speed control problem
  - Joint Development with ROS-I community - [robodk_post_processor](https://github.com/ros-industrial/robodk_postprocessors)

  *check [fanuc_grinding](https://gitlab.com/InstitutMaupertuis/fanuc_grinding) code to think about how it works with RoboDK*

***

- Hybrid Planning Visualization Demo (in Rviz) (1 week)
  - replace gh-computed guiding curve part in framefab printing
  - offset problem (collision between tip and parts with volume)
  - Trajectory Tag Problem
  *check godel's code*

***

- Hybrid Planning tested on PostProcessor 
  - Trajectory's tag should be integrated

***

- **Integrate Framefab sequence** [Need Time and Effort]
  - a new planning graph method should be proposed and implemented. Similar to the one used in Descartes.

***

- Test the entire workflow on real robot, without hardware IO (extrusion, cooling etc)

***

- Integrate IO commands & Customized Modification
  - Maybe find out a way to link with gh or get a rviz QtPlugin (with interactive marker)

***

- Print Test
