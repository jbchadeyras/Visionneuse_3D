[readme.md](https://github.com/user-attachments/files/37064991/readme.md)
# Visionneuse 3D Anatomique & Préparation Impression 3D

Application web autonome dédiée à la visualisation interactive de reconstructions anatomiques 3D (`.OBJ` / `.ZIP`), à l'exploration par plans de coupe type scanner et à la préparation directe pour l'impression 3D.

🔗 **Accès direct en ligne :** [https://jbchadeyras.github.io/Visionneuse_3D/](https://jbchadeyras.github.io/Visionneuse_3D/)

> 🔒 **Confidentialité garantie (100 % local)** : Aucun fichier anatomique n'est jamais envoyé sur un serveur. L'ensemble de la lecture, des calculs de volumes, du rendu WebGL et des exports est exécuté **exclusivement en local** dans le navigateur de votre Mac, iPhone ou iPad.

---

## Fonctionnalités principales

### Importation & Alignement spatial strict
* **Formats supportés** : fichiers `.OBJ` standards (`v X Y Z`) et étendus avec couleurs par sommet (`v X Y Z R G B A`), ainsi que les archives **`.ZIP`** contenant plusieurs `.OBJ` (pratique sur iPhone/iPad).
* **Glisser-déposer direct** n'importe où dans la fenêtre sur macOS, ou import depuis **Fichiers / iCloud Drive** sur iOS.
* **Intitulés exacts préservés** : respect strict des noms de fichiers `.OBJ` et des groupes internes (`o` / `g`), avec renommage manuel en un clic.
* **Recalage automatique garanti** : toutes les structures importées partagent le même repère spatial d'origine sans aucun décalage.

### Régions, Couleurs, Transparence & Volumes
* **Sélection directe en 3D** : cliquez (ou touchez) n'importe quelle structure dans la scène pour la mettre en évidence et synchroniser sa fiche.
* **Couleurs franches et denses** par défaut, avec teinte **blanc cassé cartilagineux** appliquée automatiquement à l'axe trachéobronchique.
* **Contrôle par région** : curseur d'opacité/transparence individuel (100 % opaque par défaut), visibilité, mode **Solo** et personnalisation de couleur.
* **Volumes exacts en mm³ et cm³** : calculés par la méthode des tétraèdres signés pour chaque région, avec récapitulatif global et **export CSV** copiable en un clic.
* **Règle 3D** : mesure précise de distance en millimètres entre deux points sur le modèle.

### Coupes Scanner 3D (Volumes pleins)
* **Rendu 100 % plein** grâce au bouchage solide par *stencil buffer* permettant de lire l'anatomie interne sur chaque tranche.
* **Trois plans anatomiques** :
  * **Axiale (Z)** orientée par défaut **du Bas vers le Haut** afin qu'une vue inférieure corresponde fidèlement à une coupe scanner.
  * **Coronale (Y)** (*Antérieure → Postérieure*).
  * **Sagittale (X)** (*Droite → Gauche*).
* **Navigation fluide** : défilement à la molette (pas de `1 mm`), alignement caméra instantané sur la tranche (**Scanner / Face / Profil**) et mode **Ciné-Scanner** (balayage automatique continu).

### Rendu organique (type ZBrush) & Lumière
* **Lissage organique de Taubin** (préservant le volume) avec soudure automatique des sommets pour supprimer l'aspect polygonal des segmentations scanner.
* **Subdivision fine (×4 triangles)** optionnelle pour lisser les silhouettes.
* **3 modes de rendu** : *Satin ZBrush*, *MatCap* sculptural et *Brut*.
* **Outil Lumière & Reflets** : sphère directionnelle interactive, préréglages (*Studio*, *Clinique*, *Sculpt*, *Mat*) et réglages fins (intensité, ambiante, vernis/reflets, brillance, contour lumineux).

### Orientation & Vues anatomiques
* **Vues de référence anatomiques** : *Antérieure*, *Postérieure*, *Latérale D*, *Latérale G*, *Supérieure*, *Inférieure* et *Isométrique*.
* **Rotations standardisées visuelles** : flèches directement superposées à la vue 3D (quarts de tour et demi-tours dans les plans Axial, Coronal et Sagittal) avec projection d'un arc fléché 3D au survol.

### Préparation Impression 3D & Exports
* **Plateau d'impression virtuel** configurable (Bambu Lab, Prusa, Creality ou dimensions personnalisées) avec pose automatique à plat (`Z = 0`).
* **Manipulation directe de la pièce** à la souris ou au doigt : *Déplacer XY*, *Hauteur Z*, *Pivoter* et empreinte visuelle au sol indiquant en direct le respect des limites du plateau.
* **Diagnostic & Estimation** : contrôle d'étanchéité (*watertight* / arêtes ouvertes) et estimation de la masse de filament **PLA** selon le taux de remplissage.
* **Exports 3D prêts pour le slicer** :
  * **`.3MF`** multi-pièces conservant les noms et les couleurs.
  * **`.STL`** binaire (fusionné ou un fichier par région).
  * **`.OBJ`** nettoyé (`v X Y Z` standard).
* **Capture PNG** haute qualité en un clic.

---

## Utilisation sur macOS & iPhone / iPad

L'interface s'adapte automatiquement au navigateur et à la taille d'écran :

* **Sur macOS (Safari, Chrome, Firefox)** : colonne latérale complète avec encarts dépliables, glisser-déposer direct et raccourcis souris (`Maj` + glisser en mode Impression 3D).
* **Sur iPhone & iPad (Safari iOS)** :
  * **Tiroir inférieur coulissant** (*Bottom Sheet*) à 3 hauteurs pour régler les coupes ou l'opacité tout en gardant la 3D visible au-dessus.
  * **Curseur Scanner vertical au pouce** sur le bord droit en plein écran.
  * **Gestes tactiles natifs** : 1 doigt pour orienter/manipuler, 2 doigts pour zoomer et déplacer la caméra.

### Installer sur l'écran d'accueil d'un iPhone
1. Ouvrez [https://jbchadeyras.github.io/Visionneuse_3D/](https://jbchadeyras.github.io/Visionneuse_3D/) dans **Safari**.
2. Touchez le bouton **Partager** puis **Sur l'écran d'accueil**.
3. Validez : l'application **Anat3D** s'ouvrira ensuite en plein écran sans barre d'adresse.

---

## Architecture technique

Le projet repose sur un fichier autonome unique (`index.html`), sans étape de compilation ni serveur backend :
* **WebGL / 3D** : [Three.js (r128)](https://threejs.org/) + `OrbitControls`
* **Archives `.ZIP` & `.3MF`** : [JSZip](https://stuk.github.io/jszip/)
* **Interface** : [Tailwind CSS](https://tailwindcss.com/)
