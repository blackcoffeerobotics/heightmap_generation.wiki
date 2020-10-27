## Project Description

The following codebase achieves the objective of projection of two-dimensional grayscale terrain images, as well as the projection of occupancy 2D grid maps.
Gazebo handles this by percieving height as a function of how bright the pixel is. Therefore, grayscale images can easily converted into 3D projections. 

(*tested on ros-noetic with Gazebo-11*)

## Installation

The repository as a whole is a ROS package, and hence needs to built in a ROS workspace.

* Clone the repository in the `src` folder of your `$WORKSPACE` directory:

       git clone https://github.com/blackcoffeerobotics/heightmap_generation.git

* Build the package in your workspace:

      cd $WORKSPACE/ && catkin_make
      
* To prevent repeated sourcing of your `devel/` folder of your workspace, run the command to add a sourcing command to your bash script:

      echo "source $WORKSPACE_DIR/devel/setup.bash" >> ~/.bashrc && exec bash

* Launch an empty world using the package:

      roslaunch heightmap_generation sim.launch

* The script launches an empty world with a Sun, clouds and a ground plane situated at the origin:

<img src="https://user-images.githubusercontent.com/45683974/97198078-6cc09c80-17d4-11eb-82f9-4f838a0eabbc.gif" width="900" height="500">
