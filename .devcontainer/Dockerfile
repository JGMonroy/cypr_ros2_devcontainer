FROM osrf/ros:jazzy-desktop

# Add ubuntu user with same UID and GID as your host system, if it doesn't already exist
# Since Ubuntu 24.04, a non-root user is created by default with the name vscode and UID=1000
ARG USERNAME=ubuntu
ARG USER_UID=1000
ARG USER_GID=$USER_UID
RUN if ! id -u $USER_UID >/dev/null 2>&1; then \
        groupadd --gid $USER_GID $USERNAME && \
        useradd -s /bin/bash --uid $USER_UID --gid $USER_GID -m $USERNAME; \
    fi
# Add sudo support for the non-root user
RUN apt-get update && \
    apt-get install -y sudo && \
    echo "$USERNAME ALL=(root) NOPASSWD:ALL" > /etc/sudoers.d/$USERNAME && \
    chmod 0440 /etc/sudoers.d/$USERNAME

# Switch from root to user
USER $USERNAME

# Add user to video group to allow access to webcam
RUN sudo usermod --append --groups video $USERNAME

# Update all packages
RUN sudo apt update && sudo apt upgrade -y

# Install Git
RUN sudo apt install -y git

# Rosdep update
RUN rosdep update

# Source the ROS setup file
RUN echo "source /opt/ros/${ROS_DISTRO}/setup.bash" >> ~/.bashrc

################################
## ADD ANY CUSTOM SETUP BELOW ##
################################

# Download and extract CoppeliaSim Edu (Adjust version/link as needed for your course)
# We place it in /opt/coppeliasim so it is accessible globally
# Coppelia EDU 4_7 (Ubuntu 24.04)
#RUN wget -q https://www.coppeliarobotics.com/files/CoppeliaSim_Edu_V4_7_0_Ubuntu24_04.tar.xz -O /tmp/coppeliasim.tar.xz && \
#    mkdir -p /opt/coppeliasim && \
#    tar -xJf /tmp/coppeliasim.tar.xz -C /opt/coppeliasim --strip-components=1 && \
#    rm /tmp/coppeliasim.tar.xz

# Set Environment Variables so the system always knows where CoppeliaSim lives
#ENV COPPELIASIM_ROOT_DIR=/opt/coppeliasim
#ENV PATH="${PATH}:${COPPELIASIM_ROOT_DIR}"

# Create the ROS2 workspace directory structure
ENV WORKSPACE_DIR=/home/$USERNAME/cypr_ws
RUN mkdir -p ${WORKSPACE_DIR}/src

# Change ownership of the entire workspace directory to the non-root user
RUN chown -R $USERNAME:$USERNAME ${WORKSPACE_DIR}

# Switch back to your workspace directory
WORKDIR ${WORKSPACE_DIR}
