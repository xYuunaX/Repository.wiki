Hyper-V and Linux Subsystem Enabled
https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi

In PowerShell 'wsl --set-default-version 2'

https://www.freedesktop.org/wiki/Software/PulseAudio/Ports/Windows/Support/

On Windows Server: /etc/default.pa

load-module module-waveout sink_name=output source_name=input **record=0**
load-module module-native-protocol-tcp **auth-anonymous=1**

/etc/daemon.conf
exit-idle-time = **-1**

Run PulseAudio to generate .pulse-cookie, transfer over client ~/ folder.

On Linux Client: /etc/client.conf

default-server = <Windows IP Address>

/etc/default.pa
load-module module-native-protocol-tcp

Pulseaudio -D



