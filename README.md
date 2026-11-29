# 🎹 Gamme de Do — le jeu

Mini-jeu dans le navigateur pour travailler la **gamme** et l'**arpège de Do majeur** au piano, avec un clavier MIDI branché en USB. En option, une **caméra** vérifie le doigté.

## Lancer le jeu

1. Brancher le piano numérique en USB.
2. Ouvrir `index.html` dans **Chrome** ou **Edge** (le MIDI n'est pas géré par Firefox ni Safari).
3. Cliquer sur **Connecter le MIDI**, puis **▶ Jouer** (ou Espace).

**Clavier sans MIDI** : bouton **🎚️ Entrée audio**. Brancher la sortie casque / ligne du clavier sur l'entrée ligne ou une carte son USB de l'ordinateur (un micro fonctionne aussi), choisir l'entrée et régler la sensibilité. Le jeu reconnaît la note jouée (une main à la fois).

Sans aucun clavier, on peut tester avec les touches `Q S D F G H J K L M` du clavier d'ordinateur (AZERTY).

Les octaves sont nommées en **notation internationale** : le do du milieu du clavier (4e Do en partant de la gauche sur 88 touches) s'appelle **Do4**.

## Fonctions

- **Exercices** : gamme de Do ou arpège Do-Mi-Sol ; main droite, gauche ou les deux ; montée, descente ou aller-retour ; doigtés affichés sur la piste et le clavier.
- **Octaves à cocher** : 1 (noires), 2 (croches), 3 (triolets), 4 (doubles-croches). Une octave = série simple ; plusieurs = **enchaînement sans pause** (ex. 2 → 3 → 4), en mode « Accélère » (même pulsation) ou « Même vitesse de doigts ».
- **Mode Jeu** : points (Parfait 100 / Bien 50), combos ×2 à ×4, 3 cœurs, tempo qui monte après chaque série sans faute (palier réglable).
- **Mode Entraînement** : sans cœurs ; option **Pause pour revoir** après chaque série (vue de toute la série, avance / retard de chaque note).
- **Mode Libre** : vitesse atteinte (tempo réel et notes/min, détail par palier), régularité, record de vitesse ; métronome continu en option.
- **Vérification de l'octave** : la 1re note fixe l'octave de départ, ensuite chaque note doit être dans la bonne octave.
- **Métronome avancé** : temps par mesure (1 à 6), accent réglable par temps, subdivisions entendues (auto selon l'octave, ou manuelles).
- **Analyse du tempo** : « cible 60 → joué à 65 », tendance (accélère / ralentit), courbe note par note.
- **Récap de séance** (montée / descente / total ou par palier, moyennes, écart à la cible) et **historique par jour**, gardés dans le navigateur.
- **Son de piano** General MIDI (Acoustic Grand Piano) pour l'exemple, et en option quand on joue (claviers sans haut-parleurs).
- Réglages repliables : zone de jeu agrandie pendant la partie.

## Caméra et doigté (facultatif)

1. Utiliser un smartphone comme webcam (par exemple **Iriun Webcam** sur le téléphone et l'ordinateur), placé derrière le clavier, tourné vers le joueur et incliné vers le bas.
2. Dans la section **📷 Caméra — doigté**, cliquer sur **Activer la caméra**, choisir la zone du clavier, puis **📐 Calibrer** (un clic sur le bord avant de chaque Do de la zone).
3. Pendant le jeu, chaque note jouée est comparée au doigté attendu (pastille verte / rouge, résumé en fin de série).

Le suivi des mains utilise **MediaPipe Hand Landmarker** (modèle téléchargé au premier lancement, connexion Internet nécessaire). La caméra ne fonctionne pas dans une fenêtre d'aperçu intégrée : ouvrir le jeu directement dans le navigateur.

## Crédits

Échantillons de piano : **FluidR3 GM** (Frank Wen), licence [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), via [midi-js-soundfonts](https://github.com/gleitz/midi-js-soundfonts).
Suivi des mains : [MediaPipe](https://developers.google.com/mediapipe) (Google, Apache 2.0).
