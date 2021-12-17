## Comment programmer notre arduino ?

> 1. Télécharger [Visual studio code](https://code.visualstudio.com/)
> 2. Installer l'extension [PlatformIO IDE](https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide)

### Ouvrir le projet

> 1. Cliquer sur le **logo de maison** en bas à gauche
>
> ![image](https://user-images.githubusercontent.com/65437977/146506016-ef4b4458-8439-4939-95e6-82753f797f75.png)
>
> 2. Dans l'onglet **Home**, cliquer sur **Open Project** et sélectionner le dossier `main_stuff` qui a été cloné au préalable
>
> ![image](https://user-images.githubusercontent.com/65437977/146506275-be3a4ac4-8d97-4e4c-b3e9-345ac5d009b0.png)
>
> 3. Si les `include` ne marchent pas, il faut installer les dépendances depuis l'onglet **Librairies** ou bien depuis le site de [librairies PlatformIO](https://platformio.org/lib)

### Compiler et upload le projet sur l'Arduino

> Avant de commencer, il faut préciser que PlatformIO détecte automatiquement le port série de l'Arduino, mais on peut le spécifier dans le fichier `platformio.ini`
>
> 1. Pour compiler le code, il faut cliquer sur le bouton **PlatformIO: Build**
> 
> ![image](https://user-images.githubusercontent.com/65437977/146506482-1de5c379-48d7-497e-ab0a-9b4069034d9c.png)
>
> 2. Pour compiler et upload le code sur l'arduino, cliquer sur le bouton **PlatformIO: Upload**
>
> ![image](https://user-images.githubusercontent.com/65437977/146506626-a5246059-ac5c-42a0-b298-0c75d8569988.png)
>
> 3. Pour le moniteur série, cliquer sur le bouton **PlatformIO: Serial Monitor**
>
> ![image](https://user-images.githubusercontent.com/65437977/146506736-9ce12d0e-8b07-45a9-a9cc-3afb1d9daf69.png)
