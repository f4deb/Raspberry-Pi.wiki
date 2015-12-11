#Désactiver la veille d’écran.

##1) Installation des utilitaires X11 :

pi@framboisepi ~ $ sudo apt-get install x11-xserver-utils

pi@framboisepi ~ $ sudo apt-get install x11-xserver-utils

##2) Modification du fichier de configuration de LXDE :

###Ouvrir :
/etc/xdg/lxsession/LXDE/autostart

###Chercher et supprimer :

@xscreensaver -no-splash
	
###Ajouter :

@xset s off
@xset -dpms
@xset s noblank

# Redémarrer le Raspberry Pi.