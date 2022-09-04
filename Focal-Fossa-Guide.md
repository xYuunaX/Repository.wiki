**PLEASE ADVISE THIS IS NOT MY GUIDE, IM SAVING A COPY IN MY REPOSITORY**

Install focal Fossa with this command: sudo crouton -r focal -t xorg,audio,core,gtk-extra,x11,xfce. Wait for crouton to do its thing. Create a username and pass, then sudo enter-chroot and enter the following commands:

sudo apt-get remove --purge pulseaudio alsa-base
sudo apt-get install alsa-base
sudo usermod -a -G hwaudio "$USER" This command adds you to the hardware audio group.
Exit the chroot, then on Chrome-OS, enter the following command:
sudo initctl stop cras
This stops cras (the default audio server crouton uses, which doesnt work so is useless).
Then sudo enter-chroot again and enter the command:
cat /proc/asound/cards.
This will list off your audio cards on your chromebook, my cards name is chtmax98090 but yours may be different. The name of your card will be the second line after "1 [" e.g. mine was 1 [chtmax98090
Now enter the command nano ~/.asoundrc and paste the following:
```
# ~/.asoundrc
# overrides default alsa settings
# To revert back to CRAS, change "type hw" with "type cras". You do not have to change "card".
 
pcm.!default { 
    type hw
    card bdwrt5677
}
 
ctl.!default { 
    type hw
    card bdwrt5677
}
```
Nano may not be installed so install it using:
sudo apt install nano -y
while were at it install pulseaudio again:
sudo apt install pulseaudio -y
(the -y flag skips the yes or no confirmation with apt) Once you've pasted that into ~/.asoundrc, use the keybind: ctrl+o to save and press enter, then ctrl+x to exit. Next install gnome control center if not already installed using:
sudo apt install gnome-control-center
Then when its installed exit the chroot and start xfce using:
sudo startxfce4
Go to your settings and click session and startup (or something like that)
then click applications startup at the top and click add at the bottom.
We need to execute two commands at startup: You can name these whatever you want with a description of whatever you want but for the command we need these commands:
pulseaudio --start
then click ok
now click add one more time, again the title and description can be whatever you want but the command must be:
xfce4-panel
The pulseaudio start command starts the pulseaudio server and the panel command insures the panel starts everytime. (otherwise you may have a hard time using your applications)
Now in order for audio to start working, exit the chroot and start xfce again. Now just customize and your done!