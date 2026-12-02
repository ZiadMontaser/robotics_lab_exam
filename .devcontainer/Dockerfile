# ROS1 Noetic (Ubuntu 20.04) + Gazebo 11 + TurtleBot3, built to work fully OFFLINE.
FROM osrf/ros:noetic-desktop-full

ARG USERNAME=ros
ARG USER_UID=1000
ARG USER_GID=1000
ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && apt-get install -y --no-install-recommends \
    # dev tools
    sudo git vim nano tmux gdb less wget curl bash-completion \
    build-essential cmake python-is-python3 python3-pip python3-catkin-tools \
    mesa-utils libgl1-mesa-dri x11-apps \
    # ROSSimulationTutorial deps (Noetic equivalents of its Kinetic list)
    ros-noetic-turtlebot3 ros-noetic-turtlebot3-msgs ros-noetic-turtlebot3-simulations \
    ros-noetic-joy ros-noetic-teleop-twist-joy ros-noetic-teleop-twist-keyboard \
    ros-noetic-laser-proc ros-noetic-rgbd-launch ros-noetic-depthimage-to-laserscan \
    ros-noetic-rosserial-python ros-noetic-rosserial-server ros-noetic-rosserial-client ros-noetic-rosserial-msgs \
    ros-noetic-amcl ros-noetic-map-server ros-noetic-move-base ros-noetic-navigation \
    ros-noetic-gmapping ros-noetic-slam-gmapping \
    ros-noetic-urdf ros-noetic-xacro ros-noetic-compressed-image-transport \
    ros-noetic-rqt-image-view ros-noetic-interactive-markers \
    ros-noetic-turtlesim ros-noetic-rqt-common-plugins ros-noetic-rqt-robot-plugins \
    ros-noetic-ros-tutorials ros-noetic-roscpp-tutorials ros-noetic-rospy-tutorials \
    && rm -rf /var/lib/apt/lists/*

# Non-root user matching the host uid, so files in the workspace stay yours
RUN groupadd --gid $USER_GID $USERNAME \
    && useradd -m -s /bin/bash --uid $USER_UID --gid $USER_GID -G sudo,video $USERNAME \
    && groupadd -f -g 990 render && usermod -aG render $USERNAME \
    && echo "$USERNAME ALL=(ALL) NOPASSWD:ALL" > /etc/sudoers.d/$USERNAME

# Gazebo model database stored locally (the exam has no internet; Gazebo hangs trying to fetch otherwise)
RUN git clone --depth 1 https://github.com/osrf/gazebo_models.git /opt/gazebo_models \
    && rm -rf /opt/gazebo_models/.git
ENV GAZEBO_MODEL_PATH=/opt/gazebo_models \
    GAZEBO_MODEL_DATABASE_URI="" \
    TURTLEBOT3_MODEL=waffle_pi \
    QT_X11_NO_MITSHM=1

USER $USERNAME
# rosdep cache so `rosdep` works offline
RUN rosdep update --rosdistro noetic || true

RUN { \
    echo 'source /opt/ros/noetic/setup.bash'; \
    echo 'WS=/workspaces/lab_exam/catkin_ws'; \
    echo '[ -f $WS/devel/setup.bash ] && source $WS/devel/setup.bash'; \
    echo 'alias cm="cd $WS && catkin_make && source devel/setup.bash"'; \
    echo 'alias cw="cd $WS"'; \
    echo 'alias cs="cd $WS/src"'; \
    } >> /home/$USERNAME/.bashrc

WORKDIR /workspaces/lab_exam
