# Configuration du CHIP

Une fois le CHIP reçu, il devra être **programmé au moin une fois** dés sa réception (pour lui spécifier un nom, le connecter au wifi, installer les programmes nécessaires,...). Cette étape ne dure pas longtemps (**+- 5 minutes**). 

Munissez vous tout d'abord d'un cable USB/Micro USB et brancher votre C.H.I.P. à un ordinateur.
Attendez +- 30 secondes avant qu'une des deux leds présente sur le C.H.I.P. ne clignote puis attendez encore une petite minute avant de vous connectez à votre nano-ordinateur

* **[Connexion sur Mac OS X 10.10+](#0-connexion-sur-mac)**
* **[Connexion sur Windows 7+](#0-connexion-sur-windows)**

![](https://docs.getchip.com/images/chip_ledon.jpg)


Une fois le CHIP connecté, passons à sa configuration

1. **[Identification](#1-identification)**
2. **[Configuration du wifi](#2-configuration-du-wifi)**
3. **[Installation des programmes](#3-installation-des-programmes)**

##0. Connexion sur Mac

1. Ouvrez tout d'abbord le logiciel **terminal** présent nativement sur votre mac
2. entrez alors cette ligne **`screen /dev/tty.usbmodem`** et appuyer sur **tabulation** pour completer automatiquement la ligne. Vous devriez alors voir quelque chose comme ceci: 

	```
	screen /dev/tty.usbmodem1413
	```

3. appuyez alors sur **enter** pour vous connecter au CHIP. Vous devriez alors voir apparaitre quelque chose comme ceci: 
	
	```
	Debian GNU/Linux 8 Test ttyGS0
	
	chip login:
	```

##0. Connexion sur Windows

> Attention, la partie connexion windows est n'a pas encore complètement été testée!

1. Installez tout d'abord le programme **Putty** [disponible ici](http://www.01net.com/telecharger/windows/Internet/serveur_ftp/fiches/20166.html)
2. Cherchez le port COM de votre CHIP dans le **gestionnaire de périphérique**

	![](https://docs.getchip.com/images/win_putty_00.jpg)

3. Dans putty, sélectionnez le type de connection *Serial*, entrez le port COM dans Serial line et 115200 comme vitesse de connexion

	![](https://docs.getchip.com/images/win_putty_01.jpg)

4. Appuyez  alors sur **open** et vous devriez voir ceci apparaitre : 

	~~~bash
	Debian GNU/Linux 8 Test ttyGS0
	
	chip login:
	~~~

##1. Identification
Une fois le port série ouvert, 

1. entrez le login `root` et appuyez sur **enter**. Vous devriez alors voir ceci : 

	~~~bash
	Debian GNU/Linux 8 Test ttyGS0
	
	chip login: root
	Password:
	~~~
2. entrez alors le mots de passe `chip` et appuyez sur **enter**. (pas de panique, le mots de passe ne s'affiche pas durant sa frappe). Vous devriez alors voir quelque chose comme ceci : 

	~~~bash
	Last login: Wed Jan  4 21:05:56 UTC 2017 from 192.168.0.20 on pts/0
	Linux Test 4.4.13-ntc-mlc #1 SMP Tue Dec 6 21:38:00 UTC 2016 armv7l
	
	The programs included with the Debian GNU/Linux system are free software;
	the exact distribution terms for each program are described in the
	individual files in /usr/share/doc/*/copyright.
	
	Debian GNU/Linux comes with ABSOLUTELY NO WARRANTY, to the extent
	permitted by applicable law.
	root@chip:~#
	~~~

##2. Configuration du wifi

A écrire  ;D

~~~ bash
sudo nmcli dev disconnect wlan0
sudo nmcli device wifi connect '{wifi SSID}' password '{wifi Password}'
sudo nmcli -t -f active,ssid dev wifi | egrep '^yes' | cut -d\' -f2
~~~

##3. Installation des programmes

A écrire  ;D

~~~bash
bash <(curl -s https://raw.githubusercontent.com/Tibus/CHIP-Multiroom/master/install.sh)
~~~