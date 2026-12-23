Amplitude — L'archipel (site 2027)

Mise en ligne sur GitHub Pages : envoyer tout le contenu de ce dossier à la racine du dépôt
(index.html, assets, carnets, .nojekyll). Le navigateur de GitHub accepte 100 fichiers par
envoi : le plus simple est GitHub Desktop (glisser le dossier, Commit, Push).

Ce que contient le dossier
- index.html : la page (écran d'embarquement, archipel, 8 escales, version téléphone)
- assets/js/main.js : la scène 3D, le chemin, le son et les textes anglais
  - adresse de la bouteille à la mer : constante EMAIL ligne 13
  - liste des photos : constante GAL ligne 14 (n°, lieu, légende FR, légende EN, texte alternatif, format)
- assets/js/three.module.min.js et assets/js/jsm : moteur 3D (Three.js) et ses effets
- assets/photos : les 112 photos ; assets/thumbs : leurs versions 640 px pour la galerie ronde
- assets/audio : les 8 morceaux de l'île Son
- assets/fonts, assets/logo, assets/img : polices, logos, symboles
- carnets : les quatre Carnets Amplitude animés (n1 à n4), leurs PDF et couvertures

Remplacer le son de mer synthétisé par vos propres prises
Déposez votre enregistrement sous le nom assets/ambiance/mer.mp4 (audio AAC, en boucle,
1 à 3 minutes suffisent). Le site le détecte tout seul et l'utilise à la place des vagues
générées. Tant que le fichier n'existe pas, la console du navigateur affiche une erreur 404
sur ce chemin : c'est normal et sans effet.

Ajouter une photo
La placer dans assets/photos, sa version 640 px dans assets/thumbs, puis ajouter une ligne
à la liste GAL de assets/js/main.js.

Liens directs vers une escale : index.html#son, #photo, #carnets, #services, #projets,
#studio, #methode, #contact.
