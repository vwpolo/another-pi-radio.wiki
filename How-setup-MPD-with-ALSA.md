Music Player Daemon (MPD) is a flexible, powerful, server-side application for playing music.

https://www.musicpd.org/

All settings are in **/etc/mpd.conf**

If you type **mpc** and the output show **Volume n/a**, you need to tweak the **audio** section

First remove **Pulseaudio** package, to avoid interference.

You can get collect all the info you need from this commands:

**aplay -l**
**aplay -L**
**amixer**

(usually **alsa-utils** and **alsa-tools** packages)