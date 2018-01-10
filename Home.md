Bienvenue sur le Wiki de DataViz !

Ce Wiki est maintenu par :
- Mickael Bettinelli
- Miguel Solinas
- Théo Jaunet

Il reprend l'avancement de notre travail étape par étape.

23/11/2017
------

<img src="https://i.imgur.com/dMIFAMV.jpg" height="450px" width="300"/>

Première idée de visualisation.
Comme vous pouvez le voir, nous voudrions faire une heatmap des USA qui montrerai comment les avions voyagent à travers le pays et s'il ont du retard ou non.


7/12/2017
------

Nos précédentes idées sont mises à l'écart. Nous pensons qu'elles ne représentent pas suffisamment bien ce que nous voulons mettre en avant.
Par exemple la heatmap montre les trajets des avions, mais ne permet pas de visualiser les retards.
Nous souhaiterions qu'il soit possible d'extraire des connaissances de nos visualisations. Il faudrait par exemple qu'il soit possible de voir quelles companies sont le plus sujettes aux retards ou voir s'il existe des patterns dans les retards (jours plus touchés que d'autres, ...).


21/12/2017
------

Nouvelle idée de visualisation permettant de sélectionner les données de manière temporelle et de visualiser le retard moyen des companies aériennes en fonction des heures de vol et de la distance parcourue durant un interval de temps.

01/01/2018
------

Mise en place d'une maquette :
<img src="https://i.imgur.com/NzvpLrW.png" height="450px" width="600"/>

X = temps de vol moyen, 
Y = distance de vol moyen, 
Cercle = companie, 
(largeur du cercle = retard moyen / vol de la companie)

Un effet de hover est appliqué sur les cercles afin de voir plus en détail les données.

Les données étant très proches et les une sur les autres, nous avons choisi de mettre en place une fonctionnalité de zoom ainsi qu'un rescale des cercles. Ainsi, les données sont plus facilement analysable.
De plus, il serait intéressant d'afficher une tendance globale des retards pour chaque companies afin de voir si la période de temps choisie est suffisante ou si elle est trop courte pour en extraire des connaissances.
Actuellement la période temporelle choisie par défaut est celle couverte par le dataset (année 2008). Il serait intéressant que l'utilisateur de la visualisation puisse lui même choisir la période temporelle à visualiser à l'aide d'un slider.

02/01/2018	
------

Soucieux d'en apprendre plus sur les données, nous avons mis en places quelques visualisations basique afin d'en observer des tendances. La première visualisation fut un bar chart montrant la moyenne totale des retard pour toutes compagnies aérienne. La seconde visualisation que nous avons mis en place est un line chart montrant la moyenne des retards par jours.		
Grâce a cette visualisation, nous avons pus observer que les jours n'était pas liés entre eux et qu'il y avait parfois de grandes différences entre les jours		
<img src="https://i.imgur.com/NxVjQKU.png"/>		
Sur ce plot, la couleur représente la densité du traffic.		
<img src="https://i.imgur.com/r20KCsl.png"/>		
		
Suite à ces nouvelles, nous avons voulu savoir si le jour de la semaine pouvait avoir un impact sur le retard des avions.		
Nous avons donc fait un plot qui représente la distribution.		
<img src="https://i.imgur.com/wIYTQIN.png" height="450px" width="600" />

On peut notamment observer que certains jours on plus de retards que d'autres et que certains jour on en moyenne plus de vol.

04/01/2018
------

Fast Multidimensional Filtering for Coordinated Views
Nous avons pris l'exemple  https://alexmacy.github.io/crossfilter/ qui utilise une bibliothèque de JavaScrpit appelé crossfilter pour faire une exploration de notre basse de donnes.  
Nous avons faire une adaptation et une extension du projet original plus adapté a notre jeu de donnés.
A travers de cette visualisation c'est possible de explorer rapidement la basse de données en trouvant des patterns intéressants.  
Grace a la fonction brush c'est possible de sélectionner les donnes spécifiques comme les temps de retard max, horaires d’atterrissage.. etc.

 

![](https://github.com/Theguael/dataviz/blob/Migue/Morning.png)





05/01/2018
------

Avancement de la maquette 👍
<img src="https://i.imgur.com/bePdBi9.png" height="320px" width="1000"/>

Les ranges sliders permettent de choisir des périodes de temps sur lesquelles nous voulons visualiser les données.
Inconvénient : quelques latences lorsque les valeurs des sliders sont modifiées.
Avantage : pratique pour choisir la temporalité.

Surprise, la page du dataset annonçait des données datées de 1987 à 2008, mais la visualisation est vide sur les années précédant 2008, et impossible de trouver des dates antérieures lorsque l'on parcours le jeu de données à la main.

Concernant la visualisation, nous pouvons maintenant comparer les companies sur leurs performances à arriver à l'heure, mais pas sur les raisons de leurs retards. Un moyen de voir pourquoi elles sont en retard serait intéressant. Nous avons pensé à un Pie Chart visible lors d'un mouse-on sur le cercle d'une companie qui montrerait en moyenne les raisons des retards.

06/01/2018
------

Après de nombreux debugs et optimisations du bubble chart nous cherchons à implémenter de nouveaux graphiques permettant la visualisation de nouvelles données. Nous avons pensé à deux nouvelles visualisations qui réutiliseraient les interals de temps selectionnés avec le bubble chart. Ces graphiques sont donc dépendants et complémentaires. Le premier est un line chart montrant l'évolution des retards pour une companie selectionnée sur le bubble. Le bubble permet de comparer les retards entre les companies, mais ne permet pas de voir si la companie est simplement dans de mauvais jours sur la période selectionnée. Le line chart permettrait donc d'avoir un aperçu un peu plus large afin de déterminer si la valeur du bubble chart est significative ou non.
Le second graphique est un pie chart montrant les raisons moyennes des retards (comme expliqué le 05/01/2018). Contrairement à ce que nous disions le 05, nous ne pouvons pas dessiner ces charts sur le bubble sur un mouse-on car nous aurions une surcharge d'information et els charts seraient difficilement lisibles. Nous pensons donc les dessiner à coté du bubble chart lorsque l'utilisateur cliquera sur un cercle du bubble chart.

<img src="https://i.imgur.com/MFvQsBX.png" height="320px" width="650"/>

07/01/2018
------

Ajout des animations sur le bubble chart. Des animations basiques ont été ajoutées su rle pie chart, mais il figure encore quelques bugs.

Notre jeu de données étant très lourd (200+Mo), nous avons décidé l'alléger afin d'améliorer les performances de nos charts. Puisque les données sont triées dans le CSV, le but est de ne pas perdre de données sur un temps trop important. Ainsi nous ne pourrons pas simplement supprimer une moitié du dataset, mais nous devrons de manière uniforme dans tout le document.

09/01/2018
------

Comment afficher correctement les cerles du Bubble chart de manière à ce que l'on voit rapidement quelles companies ont le plus de retard et la différences de retard entre elles sans avoir besoin de passer la souris dessus pour voir les valeurs. Jusqu'à présent les cerces avaient un rayon équivalent au retard moyen de la companie qu'ils représentaient. Mais le problème est qu'il est difficile de quantifier la différence entre deux cercles car l'aire d'un cercle n'est pas linérairement proportionnelle à son rayon. Un cercle de rayon R n'aura pas une aire deux fois plus petite qu'un cercle de rayon 2R.

De plus, les cercles ne devraient pas pouvoir avoir une taille trop petite ni trop grande afin de rester visible et de ne pas cacher les autres disques. Afin de régler en partie le problème, nous avons mis en place un système de Zoom sur le chart. De cette manière l'utilisateur peut affiner la visualisation là où elle peut manquer de clarter.

Nous cherchons donc un moyen de contourner ces problèmes de tailel de disques afin que la visualisation est un intérêt.

Nous avons plusieurs piste de solution. L'une d'entre elles est de borner la taille minimum et maximum des cercles. Même la companie ayant le plus petit taux de retard sera donc visible. Pour que le chart reste interprétable, il faut donc rescale toutes les valeurs des retards des companies pour que les valeurs gardent un écart significatifs entre elles. Bien que pratique, cette solution ne permet pas de résoudre le problème d'aire des cercles.



Dernière réunion d'équipe.
Une liste de TODO (voir ci-dessous) est faites et partagée aux membres de l'équipe.
TODO:
- Fix Tooltip
- Fix Pie Chart animation
- Line Chart pour afficher tendance avec le bubble chart
- Plus distinguer la taille des disques sur le Bubble Chart
- Voir pour opti le dataset
- Merge de code
- Continuer le cahier d'avancement
- Avancer le rapport final
- Chercher et poster un template pour le site
- Loading gif
- Séparer les mini charts du Bubble
- Trouver un titre au Bubble



