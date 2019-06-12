**Est-ce que PmaControl est compatible avec Windows? Est-ce que c'est prévue ?**

Non, PmaControl n'est pas compatible avec windows, et ce n'ai pas prévu. Par ailleurs PmaControl utilise des fonctions système qu'il serait très compliqué à implémenter.

**Dans le tableau de bord principale, la version de MySQL ainsi que d'autres variables ne s'affiche plus ?**

Les données récupérer par PmaControl sont stocké à plat dans les tables qui commence par `'ts_%'` qui sont partitioné par jour pour des raisons de volumétrie et de performances, les partitions les plus anciennes sont effacé.

* Les partitions plus agées de 14 jours
* Quand la partition ou se trouve le datadir de MySQL est occupé à plus de 80%.
