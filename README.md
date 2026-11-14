# 🎹 Gamme de Do — le jeu

Mini-jeu dans le navigateur pour travailler la **gamme** et l'**arpège de Do majeur** au piano, avec un clavier MIDI branché en USB.

## Lancer le jeu

1. Brancher le piano numérique en USB.
2. Ouvrir `index.html` dans **Chrome** ou **Edge** (le MIDI n'est pas géré par Firefox ni Safari).
3. Cliquer sur **Connecter le MIDI**, puis **▶ Jouer** (ou Espace).

Sans clavier MIDI, on peut tester avec les touches `Q S D F G H J K L M` du clavier d'ordinateur (AZERTY).

## Fonctions

- **Exercices** : gamme de Do ou arpège Do-Mi-Sol, de 1 à 4 octaves (1 = noires, 2 = croches, 3 = triolets, 4 = doubles-croches).
- **Mains** : droite, gauche ou les deux ; montée, descente ou aller-retour.
- **Doigtés** affichés sur la piste et sur le clavier.
- **Mode Jeu** : points (Parfait 100 / Bien 50), combos ×2 à ×4, 3 cœurs, tempo qui monte après chaque gamme sans faute (palier réglable : fixe, +1, +2, +4, +8).
- **Mode Entraînement** : sans cœurs.
- **Mode Libre** : sans métronome, mesure la vitesse atteinte (bpm et notes/min) et la régularité, avec un record de vitesse.
- **Analyse du tempo** : « cible 60 → joué à 65 », tendance (accélère / ralentit) et courbe du tempo note par note.
- **Métronome** activable / coupé (bonus ×1,5 sans métronome), tempo saisissable, décalage de latence réglable.
- **Son de piano** General MIDI (Acoustic Grand Piano) pour l'exemple, et en option quand on joue (pour les claviers sans haut-parleurs).
- Records enregistrés dans le navigateur.

Le jeu vérifie la note et le rythme, pas encore l'octave ni le doigté.

## Prochaine étape (v2)

Vérifier le doigté avec une caméra (ancien smartphone utilisé comme webcam via DroidCam ou Iriun) et le suivi des mains MediaPipe Hands, combiné aux notes MIDI.

## Crédits

Échantillons de piano : **FluidR3 GM** (Frank Wen), licence [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), via [midi-js-soundfonts](https://github.com/gleitz/midi-js-soundfonts).
