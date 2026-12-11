# Tutoriel d'installation - PS5 Realtek vers Panasonic (BGA Tech)

Projet : interposeur PS5, remplacer la puce HDMI Realtek RTD2175P par une Panasonic MN864739.
Carte fabriquée chez JLCPCB (Gerber du dépôt BgaTech-Brazil/Realtek-Panasonic).
Compatibilité : PS5 CFI-20XX (carte mère EDM-044) et CFI-21XX (EDM-050) seulement.

## Vidéo tutoriel officielle (BGA Tech Brazil)

« INSTALLATION TUTORIAL WITH THE BOARD CREATOR, PS5 REALTEK PANASONIC SAVIOR »
35 min 48 s, publiée le 11 octobre 2026, avec Alex, le créateur de la carte.
Chaîne YouTube BGA Tech Brazil : https://www.youtube.com/channel/UCDhLJ5q9opiVvI5qHZ5sZjg

Contenu : identification de la carte, sauvegarde et flash du firmware, retrait de la puce Realtek, nettoyage des pads, alignement et soudure de l'interposeur, soudure de la puce Panasonic et du régulateur 1,8 V, vérifications de continuité.

## Manuel PDF illustré (The Geeks Garage)

Basé sur la méthode d'Alex / BGA Tech, photos du tutoriel original, mis à jour le 31 octobre 2026.
https://www.thegeeksgarage.co.uk/shop/files/TGG-PS5-Fitting-Manual.pdf

## Dépôt GitHub officiel

https://github.com/BgaTech-Brazil/Realtek-Panasonic

## BIOS Panasonic - flash obligatoire

La carte seule ne suffit pas. Sauvegarder d'abord le BIOS original, puis transférer son numéro de série de carte mère dans l'image Panasonic correspondante avant le flash.

- EDM-044 avec Realtek : EDM-040-J100-PANASONIC.BIN
- EDM-050 avec Realtek : BGA_EDM-051-PANASONIC-J104.BIN

Vérifié le 11 décembre 2026 : ce sont les deux seuls fichiers BIN actuels du dépôt officiel, 2 097 152 octets chacun.

## Pièces requises

- Carte interposeur faite chez JLCPCB
- Régulateur 1,8 V AP2112K-1.8V (SOT-25)
- Puce Panasonic MN864739
- Condensateurs récupérés de la carte d'origine
