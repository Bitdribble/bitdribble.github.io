---
layout: page
title: Robotics
---
#### Books
* [Probabilistic Robots](https://docs.ufpr.br/~danielsantos/ProbabilisticRobotics.pdf), by Thurn, Burgard, Fox (2005)
* [Programming Robots with ROS: A Practical Introduction to the Robot Operating System](https://www.amazon.com/Programming-Robots-ROS-Practical-Introduction-dp-1449323898/dp/1449323898/ref=mt_other?_encoding=UTF8&me=&qid=), by Quigley, Gerkey, Smart (2015)
* [Handbook of Discrete and Computational Geometry](https://www.amazon.com/Handbook-Discrete-Computational-Mathematics-Applications/dp/1498711391), 3rd edition, [online version](http://www.csun.edu/~ctoth/Handbook/HDCG3.html), C.D Toth et al (2017). This is a survey of the latest in computational geometry, including collision checking algorithms.
* [Springer Handbook of Robotics](https://www.amazon.com/Springer-Handbook-Robotics-Handbooks/dp/3319325507) (2008)

#### Conferences
* [ICRA](http://icra2023.org)

#### Courses
* [Stanford](https://www.youtube.com/user/stanfordonline/playlists)
  * [AA289 - Robotics and Autonomous Systems Seminar](https://www.youtube.com/playlist?list=PLoROMvodv4rMeercb-kvGLUrOq4HR6BZD)
    * Adrien Gaidon, Toyota Research Institute: [Pseudo-lidar/Monocular Depth Estimation](https://www.youtube.com/watch?v=SLEK2vAgjOI&list=PLoROMvodv4rMeercb-kvGLUrOq4HR6BZD&index=13) (2019)

#### Videos
* Matlab videos: [Understanding Kalman Filters](https://www.youtube.com/watch?v=mwn8xhgNpFY) (7 videos)
*  Michel van Biezen: The Kalman Filter [ilectureonline.com](http://www.ilectureonline.com/lectures/subject/SPECIAL%20TOPICS/26/190), [youtube](https://www.youtube.com/watch?v=CaCcOwJPytQ) (55 videos)
* Frank Dellaert: [Factor Graphs for Fast and Scalable 3D Reconstruction and Mapping](http://videolectures.net/bmvc2013_dellaert_factor_graphs/) (2013), and [tutorial](https://gtsam.org/tutorials/intro.html)
* Gavin Suddrey: [ROS1 vs ROS2](https://www.youtube.com/watch?v=g2QLZcItSMM), June 2020

#### ROSCON Talks
* Ingo Lütkebohle: [Determinism in ROS - or when things break /sometimes / and how to fix it](https://www.ros.org/news/2018/09/roscon-2017-determinism-in-ros---or-when-things-break-sometimes-and-how-to-fix-it----ingo-lutkebohle.html) (2017)
* Nicolo Valigi, Cruise: [Lessons learned building a self-driving car on ROS](https://vimeo.com/292693011) (2018), [slides](https://roscon.ros.org/2018/presentations/ROSCon2018_LessonsLearnedSelfDriving.pdf)
* Ingo Lütkebohle: [ROS 2 Tracing Performance Analysis and Execution Monitoring](https://www.youtube.com/watch?v=PEBJU7bFf-o)
* [Doing Real-Time with ROS 2: Capabilities and Challenges](https://www.apex.ai/roscon2019)
See more on the [ROSCON web site](https://roscon.ros.org/world/2020/)
* ROS World 2020: [Navigation2: The Next Generation Navigation System](https://vimeo.com/showcase/7812155/video/480604621), using Behavior Tree navigator with runtime-configured BT XML files

#### Classes
* Udacity: [Artificial Intelligence for Robotics](https://classroom.udacity.com/courses/cs271), [youtube videos](https://www.youtube.com/watch?v=Uqt_pRbR8rI)
* Wolfram Burgard: [Introduction to Mobile Robotics - SS 2018](http://ais.informatik.uni-freiburg.de/teaching/ss18/robotics/)
  * [Laboratory, Deep Learning for Autonomous Driving](http://ais.informatik.uni-freiburg.de/teaching/ss18/driving_lab/)

#### Papers
* [Benchmarking Model-Based Reinforcement Learning](https://arxiv.org/pdf/1907.02057.pdf), by Wang et al (2019)
* [Deep Reinforcement Learning in a Handful of Trials using Probabilistic Dynamics Models](https://arxiv.org/abs/1805.12114), by Chua et al (2018)
* [Inferring Human Intent from Video by Sampling Hierarchical Plans](https://web.cs.ucla.edu/~sholtzen/assets/IROS_2016_camera.pdf), S. Holtzen, Y. Zhao et al (2016)
* [Learning Spatiotemporal Occupancy Grid Maps forLifelong Navigation in Dynamic Scenes](https://arxiv.org/pdf/2108.10585.pdf), H. Thomas et al (2021)

#### Middleware
* [CyberRT vs ROS Differences](https://github.com/ApolloAuto/apollo/issues/6529)
* [ROS on DDS](https://design.ros2.org/articles/ros_on_dds.html). This article was written at a time before decisions were made to use DDS and RTPS as the underlying communication standards for ROS 2.
* [EEROS](https://wiki.eeros.org)

#### ROS modules
* [rosserial](http://wiki.ros.org/rosserial) wraps standard ROS serialized messages and multiplexes topics and services over a character device such as a serial port or network socket
* [rosbridge](http://wiki.ros.org/rosbridge_suite) provides a JSON API to ROS functionality for non-ROS programs. 

#### Behavior Trees
* [Behavior Trees in Robotics and AI: An Introduction](https://arxiv.org/abs/1709.00084), v4, by M. Colledanchise, P. Ögren (2020)
* [A Survey of Behavior Trees in Robotics and AI](https://arxiv.org/abs/2005.05842), M. Iovino et al (May 13, 2020)
* ROSDevCon19: [Finite State Machines are dead. Long life Behavior Trees](https://www.youtube.com/watch?v=22KUPktetzg), Davide Faconti (Jul 2019). This is a tutorial on [behaviortree.cpp](https://www.youtube.com/watch?v=22KUPktetzg), recommended to be used with [ROS actionlib](http://wiki.ros.org/actionlib)
* [py_trees](https://py-trees.readthedocs.io) documentation, [py_trees_ros](https://github.com/splintered-reality/py_trees_ros) documentation

#### Generalist Agents
* Scott Reed et al: [A Generalist Agent](https://openreview.net/pdf?id=1ikK0kHjvj), DeepMind (2022), [blog](https://www.deepmind.com/blog/a-generalist-agent)

#### Robotics Entrepreneurship
* [Mass Robotics](https://www.massrobotics.org)
  * [Newsletter](https://www.massrobotics.org/join-massrobotics/), [Calendar](https://www.massrobotics.org/events/#calendar)
* [The Robot Report](https://www.therobotreport.com/)
* [Robotics Business Review](https://www.roboticsbusinessreview.com/)
* [Collaborative Robotics Trends](https://www.cobottrends.com/)
* [Mobile Robot Guide](https://mobilerobotguide.com/)
* [Robotics 24/7](https://www.robotics247.com/)

#### News
* Brian Heater: [13 VCs talk about the state of robotics investing in 2023](https://techcrunch.com/2023/04/13/13-vcs-talk-about-the-state-of-robotics-investing-in-2023/) (2023)
* Brian Heater: [Locus Robotics CEO on the future of warehouse automation](https://techcrunch.com/2023/03/28/locus-robotics-ceo-on-the-future-of-warehouse-automation/) (2023)
* Brian Heater: [6 River Systems co-founder on the state of warehouse robots](https://techcrunch.com/2023/03/24/6-river-systems-co-founder-on-the-state-of-warehouse-robots/)
* [BrainCorp](https://braincorp.com/)

#### Grasping
See [Grasping](/robotics/grasping)

#### Links
* [AI Agents](/artificial_intelligence/agents)
* [Crypto Currencies](/crypto_currencies)
* [Machine Learning](/machine_learning)
* [Meta Learning](/meta_learning)
* [Probabilities and Statistics](/probabilities_and_statistics)
* [Reinforcement Learning](/reinforcement_learning)
* [Robotics](/robotics)
  * [Grasp](/robotics/grasp)
* [Self Driving Cars](/self_driving_cars)
