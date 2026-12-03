Le plugin OpenCV fournit le runtime natif OpenCV 4.8.0 dont AutoJs6 a besoin pour le traitement d'images. Les fonctions d'image d'AutoJs6 comme la recherche d'images, la recherche de couleurs et la correspondance de modèles en dépendent; une fois le plugin activé, AutoJs6 le charge automatiquement au besoin et les scripts restent inchangés.

### Prise en main

1. Vérifiez que ce plugin est activé dans le Centre des plugins d'AutoJs6.
2. Exécutez le premier script ci-dessous. L'affichage de la version d'OpenCV indique que le plugin fonctionne.
3. Ensuite, écrivez et exécutez comme d'habitude les scripts qui utilisent les fonctions d'image, sans configuration supplémentaire.

### Utilisation dans les scripts

Le script suivant charge OpenCV et affiche sa version, ce qui confirme que le plugin fonctionne:

```js
images.initOpenCvIfNeeded();
console.log("OpenCV version: " + org.opencv.core.Core.getVersionString());
```

Les fonctions d'image s'écrivent comme avant, par exemple pour trouver la position d'un bouton dans une capture d'écran:

```js
let point = images.findPointByImage("./screen.png", "./button.png", { threshold: 0.9 });
console.log(point);
```

- Les méthodes d'image qui dépendent d'OpenCV le chargent automatiquement; inutile d'appeler `images.initOpenCvIfNeeded()` au préalable.
- Les scripts peuvent aussi utiliser directement les classes Java d'OpenCV du paquet `org.opencv`, comme `org.opencv.core.Core` et `org.opencv.imgproc.Imgproc`; appelez `images.initOpenCvIfNeeded()` avant de les utiliser.

### Prérequis

- Android 7.0 ou version ultérieure, AutoJs6 6.8.0 ou version ultérieure.
- Le plugin n'a ni interface ni icône de lancement. AutoJs6 l'appelle en arrière-plan et il ne nécessite aucune autorisation supplémentaire.

### Questions fréquentes

**Raisons pour lesquelles l'ancienne version reste utilisée après une mise à jour du plugin**

Une fois chargé, OpenCV reste dans le processus d'AutoJs6; la mise à jour du plugin ne remplace donc pas la version en cours d'utilisation. Quittez complètement AutoJs6 puis relancez-le pour que la nouvelle version prenne effet.

**Exigences pour créer des applications destinées à plusieurs architectures**

Lorsque AutoJs6 crée une application, OpenCV provient de ce plugin. Le Centre des plugins installe la version correspondant à l'architecture de cet appareil, qui ne fournit OpenCV que pour celle-ci; pour créer des applications destinées à plusieurs architectures, installez à la place le paquet `universal` contenant toutes les architectures, disponible dans les versions publiées sur la page du projet.

Les fonctions d'image sont décrites dans [Documentation AutoJs6 > Images](https://supermonster003.github.io/AutoJs6-Documentation/#/image); les autres informations se trouvent sur la [page du projet](https://github.com/SuperMonster003/AutoJs6-Plugin-OpenCV).
