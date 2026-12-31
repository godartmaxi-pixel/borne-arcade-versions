# Borne d'arcade : versions

Une borne d'arcade sur Raspberry Pi, avec des jeux libres. Ce dépôt ne contient que les versions publiées, dans [Releases](../../releases). Les bornes reliées à Internet les installent seules, quand personne ne joue.

Chaque version comprend :

- `livraison.tar.xz` : le programme et des jeux, pour Raspberry Pi 64 bits ;
- `version.json` : son numéro, sa taille et son empreinte SHA-256 ;
- `version.json.sig` : la signature, sans laquelle une borne refuse la version.

## Licences

Les licences des jeux et des polices sont dans l'archive, dossiers `games/licences` et `theme/fonts`. Le reste est © son auteur, tous droits réservés.

Trois jeux de l'archive sont sous [GPL 3](GPL-3.0.txt), distribués sans modification. Leurs sources :

- Thwaite 0.04 : [pinobatch/thwaite-nes](https://github.com/pinobatch/thwaite-nes/tree/v0.04)
- Concentration Room 0.02a : [pinobatch/croom-nes](https://github.com/pinobatch/croom-nes/tree/v0.02a)
- Bit Bang : [BitBangGames/bit_bang](https://github.com/BitBangGames/bit_bang)

La plupart des autres grands jeux ne sont pas dans l'archive : la borne les prend chez Debian.
