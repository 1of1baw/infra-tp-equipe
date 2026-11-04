# Note sur le conflit de fusion

Cause : deux branches (fix/port-9090 et fix/port-8000) ont modifié la même ligne `port` de config.yml avec des valeurs différentes.
Git ne peut pas choisir seul quelle valeur garder, il s'arrête et écrit les deux versions entre des marqueurs.
Résolution : nous avons édité le fichier, gardé une seule valeur, supprimé les marqueurs, puis fait git add et git commit.
Pour l'éviter : travailler sur des branches courtes et fusionner souvent dans main.
Se prévenir entre coéquipiers quand deux personnes touchent au même fichier ou à la même ligne.
