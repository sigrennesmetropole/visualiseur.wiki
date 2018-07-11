## Description fonctionnelle 
Cf https://github.com/sigrennesmetropole/visualiseur/issues/8

La liste de couches *basique* ne doit avoir comme fonctionalité *que* 'nom de la couche'.

Les autres fonctionalités sont fournies par des addons (a traiter sur des pages séparées ?):
  * transparence & modification de style (#22)
  * chargement de style (#11)
  * Afficher/masquer (#9)
  * Changer l'ordre (#15)
  * Recentrer sur les données (#36)
  * Recharger la couche/Refresh auto (#45)
  * Interrogation ponctuelle avec infobulle (#10)
  * Interrogation plus avancée avec table attributaire (#54)
  * Ajouter/supprimer des couches (#16, #59, #60, #61 - si débrayé, on force l'utilisateur a utiliser la liste de couches de la carte)

On veut que la liste soit arborescente ? A voir comment le concept se mappe sur la  liste de couches du framework carto...

## Pré-requis 

## Action initiale de l'utilisateur

L'utilisateur ne choisit pas si il fait apparaitre la TOC ou non, c'est l'admin qui le configure ?

## Traitements

Récupérer la liste des couches affichée dans la zone de carto.

## État de sortie

* Affichage de la liste ordonnée dans une zone définie (flottante par dessus la carte, statique dans une panel..)
* Mise en évidence du fond de plan (#51) ?
* Les couches inactives ont leur nom grisé ?