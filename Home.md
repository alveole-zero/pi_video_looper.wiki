télécharger ETCHER https://etcher.io/

télécharger RASBIAN STRETCH https://www.raspberrypi.org/downloads/raspbian/
décompresser le RASBIAN STRETCH

-lancer ETCHER localisez et flasher le RASBIAN STRETCH sur la carte micro SD 

Brancher sur rasberry-pi:
-un écran HDMI
- cable ethernet RJ45
- une souris
- la micro SD
- une alim 5v USB

si pb de clavier qwerty vs azerty cf preferences ->Raspberry Pi configuration

suivre page https://learn.adafruit.com/raspberry-pi-video-looper/installation

__________

pour activer le ssh sur le raspberry: retirer la sd, l’ouvrir avec un ordi, et mettre un fichier texte/vide nommé « ssh » (sans extension), remettre la sd dans le rpi et voilà!

installer video looper ENSUITE

SSH

installer Raspberry Pi Finder
-> donne l’adresse ip du raspberry

(sur le terminal du raspberry lui-même, on trouvera l’adresse IP grace à la commande 
if config

(mais quid pour obtenir l’adresse Pi sur un terminal à distance quand Pi Finder marche pas ?)

sur terminal distant se connecter en tapant commande bash ssh espace suivi du nom d’utilisateur (ou nom de « connection automatique ») du Raspberry-Pi @ adresse IP, par exemple : 
ssh pi@192.168.1.2
The authenticity of host '192.168.1.36 (192.168.1.36)' can't be established.
RSA key fingerprint is 04:20:1d:fc:cb:53:59:ec:29:2f:9b:50:58:53:45:54.
Are you sure you want to continue connecting (yes/no)?
Please type 'yes' or 'no': yes
Warning: Permanently added '192.168.1.36' (RSA) to the list of known hosts.
pi@192.168.1.36's password:


//////

stopper looper à distance : 
pi@VIDEO2:~ $ sudo supervisorctl stop video_looper
video_looper: stopped
pi@VIDEO2:~ $ sudo supervisorctl start video_looper


en envois de commande unique :

ssh pi@192.168.1.3 sudo supervisorctl stop video_looper


/////

cloner la carte du système raspbian :

https://projetsdiy.fr/sauvegarder-cloner-carte-sd-raspberry-pi/
/////

checker la sortie jack vidéo : ligne de code?

//////
The default video player used by video looper is omxplayer.  This is a great general purpose video player that offloads video decoding to the Pi's GPU so it can render 720p and even 1080p video on the Raspberry Pi 1 and Pi 2.
To use omxplayer you'll want to make sure your video is encoded with an H.264 codec and is in a file format like .avi, .mov, .mkv, .mp4, or .m4v. 
