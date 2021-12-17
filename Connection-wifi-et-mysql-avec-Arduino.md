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
2. Compiler et exécuter ([lien comment le faire](https://github.com/J0bot/etml_people_counter/wiki/Setup-environnement-Arduino#compiler-et-upload-le-projet-sur-larduino))

### Comment ça marche ?

Le projet utilise la librairie [WiFiNINA](https://www.arduino.cc/en/Reference/WiFiNINA) pour se connecter au wifi.

L'Arduino MKR wifi 1010 a une carte wifi intégrée, c'est ce qui rend ce projet facile


Cette partie du code ([ref](https://github.com/J0bot/etml_people_counter/blob/20336b40924f397abc87f5c75a675e9da0c9329a/main_stuff/src/main.cpp#L273-L279)) va gérer la connexion au wifi :
```cpp
// Ici on va essayer de se connecter au wifi
  while ( status != WL_CONNECTED) {
    status = WiFi.begin(ssid, pass);
    Serial.println("Trying connection to wifi...");
    // wait 5 seconds for connection to the wifi
    delay(5000);
  }
```

## Connexion base de données mysql

1. Dans le fichier `arduino_secrets.h` changer les variables `USER_MYSQL` et `PASS_MYSQL` par le nom d'utilisateur et le mot de passe qui permet la connexion à la base de données (éviter le root root, c'est pas très sécu)
2. Changer la variable `server_addr` dans le fichier `main.cpp` ([ref](https://github.com/J0bot/etml_people_counter/blob/20336b40924f397abc87f5c75a675e9da0c9329a/main_stuff/src/main.cpp#L24)). Attention le format est : `192,168,1,36`
3. Compiler et exécuter ([lien comment le faire](https://github.com/J0bot/etml_people_counter/wiki/Setup-environnement-Arduino#compiler-et-upload-le-projet-sur-larduino))

### Comment ça marche ?

Le projet utilise la librairie [MySQL Connector Arduino](https://platformio.org/lib/show/588/MySQL%20Connector%20Arduino) pour se connecter au serveur mysql.

On va se connecter au serveur grâce au wifi qui a été setup juste avant

Cette partie du code ([ref](https://github.com/J0bot/etml_people_counter/blob/20336b40924f397abc87f5c75a675e9da0c9329a/main_stuff/src/main.cpp#L281-L326)) va gérer la connection à la db :

```cpp

//Connection to mysql database
Serial.println("Connecting...");
if (conn.connect(server_addr, 3306, user, password)) {
  //Petit delay de 1 secondes pour laisser le temps de se connecter
  delay(2000);
  Serial.println("Connection successful !");
}
else
{
  // Si la connection a vraiment fail on va afficher qu'elle a fail
  Serial.println("Connection failed.");
  delay(5000);
}
```

Le code a été fait en sorte que même si la connexion à la db ne marche pas, le code va tourner, c'est pour mieux debug et faire des tests
