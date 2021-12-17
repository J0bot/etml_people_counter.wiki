## Matériel à avoir

* Arduino MKR wifi 1010
* Routeur avec Access point en WPA2
* Serveur mysql
* Visual studio code avec PlatformIO (voir la page de [setup de l'environnement](https://github.com/J0bot/etml_people_counter/wiki/Setup-environnement-Arduino))

## Setup avant la connexion

1. Connecter le serveur au routeur avec une **adresse ipv4 statique**, ex : `192.168.1.36`
2. **Activer le DHCP** sur le routeur pour que l'Arduino en reçoive une automatiquement

## Connexion au wifi

1. Dans le fichier `arduino_secrets.h`, changer les variables `SECRET_SSID` et `SECRET_PASS` par le ssid de l'access point et son mot de passe
2. Compiler et executer ([lien comment le faire](https://github.com/J0bot/etml_people_counter/wiki/Setup-environnement-Arduino#compiler-et-upload-le-projet-sur-larduino))

### Comment ça marche ?

Le projet utilise la librarie [WiFiNINA](https://www.arduino.cc/en/Reference/WiFiNINA) pour se connecter au wifi.

L'Arduino MKR wifi 1010 a une carte wifi intégrée, c'est ce qui rend ce projet facile

[Partie du code qui va faire la connection au wifi](https://github.com/J0bot/etml_people_counter/blob/20336b40924f397abc87f5c75a675e9da0c9329a/main_stuff/src/main.cpp#L273-L279)