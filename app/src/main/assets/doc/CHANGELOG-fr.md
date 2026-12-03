******

### Historique des versions

******

# v1.1.6

###### 2026/12/03

* `Amélioration` Réécriture des instructions affichées dans le Centre des plugins en quatre parties: prise en main, utilisation dans les scripts, prérequis et questions fréquentes
* `Amélioration` Remplacement des liens vers autojs6.com par leurs adresses GitHub (ce domaine expire en mars 2027)

# v1.1.5

###### 2026/10/05

* `Amélioration` Les icônes du centre de plugins utilisent les tailles, positions, images claires et sombres et fonds circulaires réglés dans Icon Studio, avec les sources et paramètres permettant de les reproduire
* `Amélioration` Les icônes des informations d'application Android utilisent les illustrations et les fonds clairs et sombres d'Icon Studio, en conservant les images transparentes du centre de plugins et les choix du lanceur

# v1.1.4

###### 2026/09/19

* `Correctif` Avertissements de lecture SDK XML v4 avec AGP 9.1 et contrôles d'alignement natif des APK déclenchés par erreur lors de l'assemblage des tests unitaires JVM, avec les plugins de compilation partagés 1.8.3
* `Amélioration` compileSdk et targetSdk passent à 37 (Android 17) ; le comportement du plugin ne dépend pas de la nouvelle cible

# v1.1.3

###### 2026/09/13

* `Correctif` Les dates de version utilisent un format anglais uniforme
* `Correctif` Aligner la version minimale de l'hôte à l'exécution sur le manifeste r28c (5280)
* `Amélioration` Validation des versions, signatures et variantes complètes des APK avant la création des fichiers à télécharger

# v1.1.2

###### 2026/09/13

* `Amélioration` Recompilation des 4 binaires `libopencv_java4.so` (un par ABI) avec le NDK r28c (28.2.13676358, Clang 19.0.1), en conservant l'alignement `PT_LOAD` de 16 Ko et une disposition RELRO qui ne partage plus de pages avec des données inscriptibles; le manifeste de provenance, la vérification de compilation et le README ciblent désormais r28c
* `Amélioration` La version minimale de l'hôte passe au build 5280, premier build acceptant les bibliothèques natives OpenCV compilées avec r26b comme avec r28c

# v1.1.1

###### 2026/09/11

* `Amélioration` Vérification à la compilation de l'alignement des pages de 16 KB des bibliothèques natives 64 bits, avec contrôle du contrat manifest et rapports JSON

# v1.1.0

###### 2026/08/31

* `Fonctionnalité` Les téléchargements de la version regroupent désormais les 5 APK d'architecture, `SHA256SUMS.txt` et le manifeste de provenance de la compilation native afin de choisir le bon paquet et de vérifier indépendamment les fichiers
* `Correctif` Les bibliothèques natives des 4 ABI ont été reconstruites avec des segments `PT_LOAD` alignés sur 16 Ko et protégées par un contrôle de publication afin qu'OpenCV se charge sur les appareils Android à pages de 16 Ko tout en restant compatible avec ceux à pages de 4 Ko
* `Amélioration` Les instructions du centre de plugins et le README en 10 langues incluent maintenant une capture réelle de l'état activé et un script d'auto-vérification exécutable affichant la version d'OpenCV et l'ABI du processus
* `Amélioration` La détection des ABI pris en charge couvre désormais les installations universal, mono-ABI et split, poursuit l'analyse malgré des APK manquants ou corrompus et utilise au besoin la bibliothèque native extraite

# v1.0.0

###### 2026/07/22

* `Fonctionnalité` Première version officielle: fournit l'environnement d'exécution natif OpenCV 4.8.0 derrière les API d'image d'AutoJs6; l'hôte conserve l'API Java d'OpenCV appelée par les scripts, tandis que le plugin embarque `libopencv_java4.so` qui lui correspond exactement
* `Fonctionnalité` Découverte automatique et négociation de compatibilité avec AutoJs6 via les actions `org.autojs.plugin.INFO` et `org.autojs.plugin.OPENCV` (catégorie `opencv-runtime`), en exposant à l'hôte les métadonnées de version, de contrat et d'empreinte
* `Fonctionnalité` Cinq variantes d'APK: `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64`, plus un paquet `universal` tout-en-un, avec signalement dynamique des architectures prises en charge d'après le contenu réel de l'APK
* `Fonctionnalité` Métadonnées du plugin, instructions, README et changelog disponibles en 10 langues: chinois simplifié, chinois traditionnel (Hong Kong et Taïwan), anglais, français, espagnol, japonais, coréen, russe et arabe
* `Fonctionnalité` Contrôles de compilation intégrés vérifiant l'inventaire des bibliothèques natives, les architectures ELF, les hachages des charges utiles, l'empreinte de l'API Java, les classes Java OpenCV en double et les ressources de licence; les compilations publiables exigent en outre une identité de signature de confiance
* `Fonctionnalité` Textes complets des licences d'OpenCV 4.8.0 et de ses composants tiers liés statiquement intégrés à chaque APK; `libc++_shared.so` est fourni et préchargé par un hôte AutoJs6 compatible au lieu d'être dupliqué dans le plugin
* `Correctif` Reconstruction des bibliothèques natives OpenCV 4.8.0 depuis les sources officielles avec Android NDK 26 (API 24) afin que le plugin et l'hôte partagent la même famille d'environnements d'exécution C++, corrigeant les plantages d'AutoJs6 causés par des exceptions franchissant des frontières d'environnements d'exécution incompatibles
