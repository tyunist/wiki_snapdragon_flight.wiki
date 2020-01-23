# Welcome to the wiki_snapdragon_flight wiki!

## Setting up the Snapdragon drone
This wiki assumes the Snapdragon drone has been properly set up. If not, refer to the 
detailed instruction on setting up Snapdragon board
```
https://github.com/tdinesh/snavquad_interface
```

## Setting the local laptop/PC and running the Snapdragon remotely 
### Network connection
Connect your local laptop/PC to mrsl_mast network using the Ethernet cables near the Vicon table - the one that has mrsl_mast tag on it. 
Make sure you select **DHCP Client** mode from the wired-network setting on your computer. 
* Debug
You can check to make sure that you are in the mrsl_mast subnet by typing
```
ifconfig
```
and check if an IP address like **192.168.130** appears. For example, 192.168.130.110 


### SSH to the Snapdragons 
Each Snapdragon used in this demo comes with an unique id X (X = 1,...,15) shown on the tag attached to its body. 
Using these IDs to SSH to each Snapdragon. Passwords are the same,  **linaro** 
```
ssh linaro@dragonflyX
```
For example, ssh linaro@dragonfly3

* Debug 
in case (for Ubuntu 18.04) "Hostname not resolving" 
More details [here](https://bugs.launchpad.net/ubuntu/+source/systemd/+bug/1624320)
```
sudo rm /etc/resolv.conf
sudo ln -s /run/systemd/resolve/resolv.conf /etc/resolv.conf
```

* Fast SSH connection 
You can copy your ssh public key to the drone to avoid typing the password every time. This assumes you have generated an ssh public key for your laptop/PC
```
ssh-copy-id linaro@dragonflyX
```
For example,  
```
ssh-copy-id linaro@dragonfly3
```

### Setup tmux session on the Snapdragon
Copy the tmux_tag.sh file to the Snapdragon id X you are remotely logging into. Some might already have it
```
scp tmux_tag.sh linaro@dragonflyX:
```

### Run the Snapdragon remotely 
From now on, we assume you have logged into the Snapdragon which has ID X. 
For the Snapdragon, all launch files need a sudo access (specifically for device drivers). To avoid typing sudo everytime, type the following command onto the Snapdragon's terminal 
```
sudo -s
```
Run the following command. 
This will restart 'snav' (Snapdragon Navigator) and launches necessary files in tmux session. You can modify and add other launch files to this shell script
```
./tmux_snav.sh
```

Wait for snav to restart, you will hear beeps from the Snapdragon drone, type y and hit enter. Any other key will kill the tmux session. 
* Debug
After hitting **./tmux_snav.sh** and hearing no sound from the Snapdragon (suppose its power supply is still on), you should restart the Snapdragon, and get back to the 1st step (SSH connection). 

### Launch the rqt_mav_manager on your local laptop/PC
This step is to launch the GUI to control the Snapdragon on your local machine

Type the following command on another terminal on your local computer 
```
export ROS_MASTER_URI=http://dragonflyX:11311
```
Make sure to replace **X** by the exact Snapdron's ID that you are controlling. 

On the same terminal on your local computer, launch 
```
## This assumes you have quadrotor_control package in your ROS workspace and sourced.
rosrun rqt_mav_manager rqt_mav_manager
```
* Debug 
This launch assumes that you have already had the quadrotor_control package installed in your ROS workspace and you have done sourcing (source /opt/ros/<ros_version>/setup.bash; source /<catkin_workspace_name>/devel/setup.bash). If errors occur, do these two checks. 

### Fly the drone around 
From the GUI appears on your local computer, click function buttons in the following order
```
Motors ON -> take OFF -> go to 
```
To land 
```
-> land
```

## Kill the demo session
The tmux session has a kill tab. Click on it, the following command is autocompleted for convenience in the tab already. 
``` 
tmux kill-session -t tmux_tag
```
* NOte: DON'T do it while MAV is in air.

## Shutdonw the Snapdragon's computer
On the Snapdragon's terminal, type
```
sudo shutdown -h now 
```
You are ready to switch off the Snapdragon!