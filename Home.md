Welcome to the wiki_snapdragon_flight wiki!


## Detailed instruction on setting up Snapdragon board
https://github.com/tdinesh/snavquad_interface

## Connect to mrsl_mast network using the Ethernet cables near Vicon table

# SSH using mav id X. Password is linaro.
```
ssh linaro@dragonflyX
```
For example, ssh linaro@dragonfly3

* Debug: in case (for Ubuntu 18.04) Hostname not resolving https://bugs.launchpad.net/ubuntu/+source/systemd/+bug/1624320
```
sudo rm /etc/resolv.conf
sudo ln -s /run/systemd/resolve/resolv.conf /etc/resolv.conf
```

* You can copy your ssh public key to the mav to avoid typing password everytime. This assumes you have generated a ssh public key for your PC.
ssh-copy-id linaro@dragonflyX



# Copy the tmux_tag.sh to the MAV. Some might already have it
scp tmux_tag.sh linaro@dragonflyX:

# For snapdragon all launch files need sudo access (specifically for device drivers)
sudo -s

# This restarts 'snav' (Snapdragon Navigator) and launches necessary files in tmux session. You can modify and add other launch files to this shell script
./tmux_snav.sh


#Wait for snav to restart, you will hear beeps, type y and hit enter. Any other key will kill the tmux session.

#On host computer
export ROS_MASTER_URI=http://dragonflyXX:11311

## This assumes you have quadrotor_control package in your ROS workspace and sourced.
rosrun rqt_mav_manager rqt_mav_manager

## Flight
Motors ON, take OFF and fly to infinity...

## Kill the demo session
The tmux session has a kill tab. Click on it, following command is autocompleted for conviniece in the tab already. Type the session name 'tmux-tag', Enter to kill all process. DON'T do it while MAV is in air.
tmux kill-session -t tmux_tag

# Kill the drone
```
sudo shutdown -h now 
```