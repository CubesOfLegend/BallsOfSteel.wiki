# Disposition des équipes et auto-équilibrage
## Définition du nombre de joueurs par équipe

Lorsque l'arène est configurée, différents joueurs pourront y accéder en passant par le lobby de l'arène.

Un compte à rebours de 30 secondes est lancé dès que le nombre de joueurs minimum (Défini par /bos setminplayers) est atteint.

> Il faut savoir que le compte à rebours n'est pas réinitialiser à chaque fois qu'un joueur entre dans le lobby de l'arène, c'est à dire que pour une arène ou l'on a défini minimum 4 joueurs. Dès que 4 joueurs on rejoint le lobby de l'arène il reste 30 secondes pour y ajouter 4 autres joueurs et ainsi faire une partie à 8 joueurs.

Les joueurs ont jusque là choisi n'importe quelle équipe, même compléte.

Au bout des 30 secondes (Au lancement du jeu), en fonction du nombre de spawns d'équipe configuré et du nombre de joueurs disponible (Dans l'arène avec ou sans équipe), le plugin établira un nombre de joueurs par équipe (Multiple du nombre de spawns).

## Auto-équilibrage des équipes

Le nombre de joueurs par équipe étant défini, et les joueurs ayant choisi leur équipe un ré-équilibrage peut arrivé si certaines teams ne sont pas complètes.

**Exemple**

 On considère 9 joueurs A, B, C, D, E, F, G, H, I
 Nombre de joueurs par team défini automatiquement à 2

**Disposition avant équilibrage** :
*  Equipe bleu  : A, B, C  
*  Equipe jaune : D
*  Equipe verte : E,I
*  Equipe rouge : F
*  Sans équipe : G,H

**Disposition après équilibrage** :
*  Equipe bleu  : A, B,   
*  Equipe verte : E,I
*  Equipe rouge : F,G
*  Sans équipe  : H (Renvoyé au lobby principal)

Le premier joueur à être déplacé est le C, il a choisi une team, le second joueur à être déplacé est le G car plus de joueurs n'ayant choisi de team sont disponibles et il a rejoint l'arène avant H.
H reste sans équipe puisque toutes les équipes sont complètes.
