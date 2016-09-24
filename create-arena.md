* Placer les différents spawns de l'arène  

`/bos setspawn <arene> rouge`

`/bos setspawn <arene> bleu`

`/bos setspawn <arene> jaune`

`/bos setspawn <arene> vert`
 
* Placer le lobby de l'arène
  
`/bos setlobby <arene>`

* Placer le mainlobby du serveur  

`/bos setmainlobby <arene>`

* placer les bordures de l'arène. Le point enregistré est celui en dessous du joueur 

`/bos setbounds <arene> high`

`/bos setbounds <arene> low`

* placer les bordures de la zone de centre. Cela correspond à la zone sans PVP

`/bos setcenterbounds <arene> high`

`/bos setcenterbounds <arene> low`

_/!\ Hauteur de la zone à prendre en compte pour que les équipes puisse interagir ou taper au dessus ou en dessous de la zone de centre._

* placer les bordures de la zone de depot Dans cette zone, seuls les membres de l'équipe ont accès aux coffres

`/bos setdepotbounds <arene> rouge high`

`/bos setdepotbounds <arene> rouge low`

`/bos setdepotbounds <arene> bleu high`

`/bos setdepotbounds <arene> bleu low`

_/!\ Hauteur de la zone à prendre en compte pour que les équipes puisse interagir ou taper au dessus ou en dessous des zones de dépôts._

* placer les bordures des spawn d'équipe

`/bos setteamsbounds <arene> rouge low`

`/bos setteamsbounds <arene> rouge high`

_Inutile de prendre en compte la hauteur de la zone, un joueur ne pourra pas se déplacer en dessous ou au dessus d'une zone d'équipe._

* changer le nom de l'arène

`/bos setdisplayname <arene> nom`

* sauvegarder l'arène

`/bos savearena <arene>`

* définir les paramètres d'équipe

`/bos setminplayers <arene> 4`

`/bos setmaxplayers <arene> 12`

`/bos setteamminplayers <arene> rouge 1` 

`/bos setteammaxplayers <arene> rouge 3`

`/bos setteamminplayers <arene> rouge 1`

`/bos setteammaxplayers <arene> rouge 3`

* définir les items a collecter. Il suffit de prendre dans la main l'item à récolter et taper les commandes suivantes : 

`/bos setitemcollect <arene> rouge`

`/bos setitemcollect <arene> bleu`

`/bos setitemcollect <arene> jaune`

`/bos setitemcollect <arene> vert`

* créer le panneau au lobby contant: 

`ligne1: [BallsOfSteel]`

`ligne2: <arene>`
 
