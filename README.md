# DAKOR Piano

Application web pour apprendre le piano :

- **Note par note** : 34 mélodies traditionnelles et classiques, en 3 étapes (à son rythme, en rythme, avec la main gauche)
- **Avec des accords** : 18 accords et 21 morceaux, à deux mains, en 6 niveaux jusqu'à jouer comme l'original
- **Métronome** : 30 à 220 battements par minute, mesures à 2, 3, 4 ou 6 temps, tempo à taper

La vérification se fait par un clavier relié en USB (MIDI, avec Chrome ou Edge) ou, à défaut, par le micro.

## Fichiers

- `index.html` : toute l'application, sans dépendance à installer
- `manifest.webmanifest` et les images `.png` : nom et icône de l'application installée sur téléphone

## Mise en ligne

Le dossier s'héberge tel quel (GitHub Pages, Netlify…). L'adresse doit être en https : sans cela, le navigateur bloque le clavier relié et le micro.
