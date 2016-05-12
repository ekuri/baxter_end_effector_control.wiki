### Before Hand
#### Tools and software
* git

#### Get trac_ik repository
The link of trac_ik repository is https://bitbucket.org/traclabs/trac_ik.git
* run ``` git clone https://bitbucket.org/traclabs/trac_ik.git ``` to clone the repository to your current workspace
* auto-fix the dependecies by running ``` rosdep install --from-paths src --ignore-src --rosdistro indigo -y ```

### Environment setup
* Edit the CMakeLists.txt file under your package directory. Merge the follow information to it's proper position

```
find_package(catkin REQUIRED COMPONENTS
  roscpp
  rospy
  trac_ik_lib
  eigen_conversions
  kdl_conversions
)

catkin_package(
  LIBRARIES
  CATKIN_DEPENDS
    trac_ik_lib
    kdl_conversions
)

include_directories(
  ${catkin_INCLUDE_DIRS}
  ${eigen_INCLUDE_DIRS}
)
```

* Edit the package.xml file under you package. Merge the follow information to it's proper position

```
<build_depend>rospy</build_depend>
<build_depend>roscpp</build_depend>
<build_depend>trac_ik_lib</build_depend>
<build_depend>kdl_conversions</build_depend>

<run_depend>kdl_conversions</run_depend>
<run_depend>trac_ik_lib</run_depend>
<run_depend>rospy</run_depend>
<run_depend>roscpp</run_depend>
```

### Coding with trac_ik
* To use trac_ik in you code, first include the trac_ik header file ``` #include <trac_ik/trac_ik.hpp> ```
* The whole process is:
  * create the trac_ik_solver
  * get kdl chain
  * get lower joint limits and upper joint limits
  * create nominal joint array (tell trac_ik_solver what joints angle to start compute with)
  * use the trac_ik_solver to compute IK

#### Create trac_ik_solver
The constructor of trac_ik_solver is ``` TRAC_IK::TRAC_IK(std::string chain_start, std::string chain_end, std::string urdf_param, double timeout, double eps) ```

* ``` chain_start ``` is the link that link first joint
* ``` chain_end ``` is the link that link last joint
* ``` urdf_param ``` is the parameter name of urdf message (normally "/robot_description")
* ``` timeout ``` the max time that one computation could spend
* ``` eps ``` error tolerance

#### Get the kdl chain
Assume we have created a trac_ik_solver name ``` tracik_solver ``` (we will keep this assumption), we could invoke ``` bool valid = tracik_solver.getKDLChain(chain) ``` to get the chain. If there was no valid KDL chain found, the ``` valid ``` will be false.

#### Get lower joint limits and upper joint limits
Invoke ``` valid = tracik_solver.getKDLLimits(ll,ul) ``` to get them. If there were no valid KDL joint limits found, the ``` valid ``` will be false.

#### Create nominal joint array
Create ``` KDL::JntArray ``` to hold the each middle of lower joint limits and upper joint limits

#### Use the trac_ik_solver to compute IK
The prototype is ``` int TRAC_IK::TRAC_IK::CartToJnt(KDL::JntArray &nominal, KDL::Frame &end_effector_pose, KDL::JntArray &result) ```
* ``` nominal ``` start joint angles of computation
* ``` end_effector_pose ``` cartesian pose of end effector
* ``` result ``` holds the result of IK

### Samples
For more details pleased see the [sample](https://github.com/ekuri/baxter_end_effector_control/blob/master/src/end_effector_trac_ik_solver.cpp) for baxter.
