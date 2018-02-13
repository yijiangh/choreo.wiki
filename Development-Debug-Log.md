#### Feb 13 2018 - base position records

Voronoi - x 700 y 0 z 23.5

Mars - x 670 y 0 z 23.5

#### May 6 2017 - connect QCombobox to signal not working

> Object::connect: No such slot framefab::FrameFabRvizPanel::getScaleFactor()

Please remember to declare public Q_SLOT**S**: instead of public Q_SLOT: for slot function. 

#### June 1 2017

Analysis of Simple_node - understanding move_group mechanism

None of the incoming action/goal is working (has data) for move_group, all the planning & execution is called in simple_node.cpp using (not working through the action/goal):

`  ros::ServiceClient executeKnownTrajectoryServiceClient = node->serviceClient<moveit_msgs::ExecuteKnownTrajectory>(`
      `"/execute_kinematic_path");`
  `if (group->computeCartesianPath(way_points_msg, 0.05, 0, srv.request.trajectory) < 0.95)`
  `{`
    `// No trajectory can be found, aborting and sending error message:`
    `res.ReturnStatus = false;`
    `res.ReturnMessage = "Cannot reach pose!";`
    `return true;`
  `}`

  `executeKnownTrajectoryServiceClient.call(srv);`

#### June 5 2017
undefined reference to member function declared in another catkin package:

The compiler need to know the existence of this function, by claiming it in catkin_packge:

`catkin_package(`
  `INCLUDE_DIRS`
    `include`
  `LIBRARIES`
    `${PROJECT_NAME}`
`)`