To find out how ROS works and what tools exist, visit https://www.ros.org/

The system architecture is the following:
If you are not using the real jackal and are running the provided docker containers, then a roscore will be running inside the docker container. Additionally all ros nodes for simulating and navigating jackal will run in the container. The last item is the rosbridge, which enables other components in the network to access the ros network. 

The unity app connects to the port of the websocket (usually 9090) which is mapped from inside the container to the host system (also to 9090) and communicates with the other ros nodes like that.