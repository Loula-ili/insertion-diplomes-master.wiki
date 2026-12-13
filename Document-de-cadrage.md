# Document de cadrage

**Sujet :** Que deviennent les diplômés ? Insertion professionnelle et salaires après un diplôme universitaire en France
**Groupe :** Ilicia, Yasmina

**Question retenue :** *Comment pourrait-on permettre à un étudiant de licence qui choisit son master de comparer la vitesse d'accès à un emploi stable selon les disciplines ?*

---

## 1. Problème abordé et besoin

Quand un étudiant de licence choisit son master, il sait rarement ce qui l'attend après le diplôme. Le ministère publie pourtant des taux d'emploi à 6, 12, 18, 24 et 30 mois pour chaque master. Mais ces chiffres sont dans de grands tableaux, ou affichés comme un seul chiffre par formation sur Mon Master. On ne voit donc ni **en combien de temps** les diplômés trouvent un emploi stable, ni **comment une discipline se place par rapport aux autres**. Les écarts sont pourtant importants. Dans les masters de sciences, technologies, santé (STS), 70 % des diplômés salariés ont un emploi stable (CDI ou fonction publique) vers 8 mois. En lettres, langues, arts (LLA) et en sciences humaines et sociales (SHS), ce seuil n'est pas atteint au bout de 30 mois. Notre visualisation veut rendre cette **vitesse d'insertion** facile à lire et à comparer.

## 2. Public cible et tâches

**Public principal :** les étudiants de licence (L2-L3) qui choisissent leur master. Ils ne sont pas spécialistes des statistiques.

**Les 3 tâches :**
1. **Trouver en combien de temps sa discipline atteint 70 % d'emplois stables parmi ses diplômés salariés**, ou voir qu'elle ne l'atteint pas en 30 mois.
2. **Comparer sa discipline à une autre discipline et à la moyenne des masters**, de 6 à 30 mois.
3. **Repérer les disciplines qui partent de bas mais progressent le plus** entre 6 et 30 mois.

**Pourquoi ces tâches :** elles répondent au mot « vite » de la question. La tâche 1 mesure un délai, la tâche 3 une progression : un seul taux à un seul moment ne suffirait pas. Elles suivent aussi le parcours de l'étudiant : il situe d'abord sa discipline parmi les autres (tâche 3), puis il regarde la sienne en détail (tâche 1) et la compare à une autre (tâche 2). Enfin, toutes les données nécessaires sont dans InserSup.

## 3. Sources de données

| Source | Intérêt principal | Limites |
|---|---|---|
| [**InserSup** (MESR-SIES)](https://data.enseignementsup-recherche.gouv.fr/explore/dataset/fr-esr-insersup), édition 2026_S1, masters promotion 2022 | Taux de sortants en emploi stable à 6, 12, 18, 24 et 30 mois, par domaine, discipline et établissement. Nombre de sortants (pour pondérer). Salaires, genre. | Selon la [note méthodologique](https://www.enseignementsup-recherche.gouv.fr/sites/default/files/2026-01/note-m-thodologique-insersup-2025-39129.pdf), l'emploi stable est la part des emplois stables **parmi les salariés** (CDI ou fonction publique), et non parmi tous les diplômés. Les emplois à l'étranger ne sont pas comptés. Les valeurs sont masquées en dessous de 20 sortants. |
| [**Enquête IP Master** (MESR)](https://data.enseignementsup-recherche.gouv.fr/explore/dataset/fr-esr-insertion_professionnelle-master/) | Indicateurs en plus : emplois cadres, temps plein, salaire médian, part d'emplois hors région. | Enquête avec des non-réponses. Seulement 18 et 30 mois. Pas de résultats par sexe. |

**Fusion :** nous ne fusionnons pas les deux sources, car leurs méthodes et leurs délais sont différents. La visualisation repose sur InserSup. L'enquête Master sert seulement à vérifier les résultats à 18 et 30 mois.

**Calculs :** moyenne par discipline pondérée par le nombre de sortants, progression (30 mois − 6 mois), délai pour atteindre 70 % (estimé entre deux mesures).

**Plan de secours :**
- **Si des valeurs sont masquées pour une discipline :** on passe au niveau du domaine (STS, DEG, LLA, SHS).
- **Si le taux d'emploi stable seul est trompeur :** il ne dit pas combien de diplômés ont un emploi. Dans ce cas, on affiche aussi le taux d'emploi salarié, disponible aux mêmes délais.

## 4. Travaux connexes et inspirations

1. **Fiches formation de [Mon Master](https://www.monmaster.gouv.fr)**, qui affichent les indicateurs InserSup de chaque mention.
   - *Points forts :* source officielle, au niveau de la formation, au moment où l'étudiant choisit.
   - *À améliorer :* un seul chiffre, sans évolution dans le temps ni comparaison entre disciplines.
2. **[INSEE, fiche « Insertion des diplômés du supérieur »](https://www.insee.fr/fr/statistiques/8305530)** (Insee Références 2025), qui utilise aussi InserSup.
   - *Points forts :* fiche transparente (champ, source, définitions, données en xlsx). Les barres partent de 0 sur une échelle commune, et des info-bulles donnent les valeurs exactes.
   - *À améliorer :* les années sont codées par la couleur, donc on voit mal l'évolution. Les écarts entre disciplines et entre femmes et hommes sont seulement dans un long tableau. Il n'y a aucun filtre.
3. **[Céreq, enquête Génération : débuts de carrière des diplômés de master](https://www.cereq.fr/en/diplomes-master-universitaire-insertion)**.
   - *Points forts :* analyse détaillée des trajectoires et des écarts entre disciplines.
   - *À améliorer :* document statique, génération 2017, pas d'interaction.
4. **[Céreq, outil interactif « Insertion professionnelle après la fin des études »](https://cereq-data-visualisation.shinyapps.io/diplomes_6ans/)** (enquête Génération 2017).
   - *Points forts :* page claire et sobre. Les sources et les définitions sont affichées et les données sont téléchargeables.
   - *À améliorer :* un seul diplôme s'affiche à la fois, donc on ne peut pas comparer. Le bouton « 3 ans / 6 ans » remplace une vue par l'autre au lieu de montrer l'évolution. Il n'y a ni discipline, ni sexe.

## 5. Organisation du groupe

- **Communication :** WhatsApp pour s'organiser, Discord pour travailler à distance, GitHub pour le code, le Wiki et le suivi des tâches (issues).
- **Sessions de travail :** une séance commune par semaine, à la bibliothèque ou chez l'une de nous, jusqu'à la soutenance. Entre les séances, chacune avance sur ses issues GitHub ; pendant la séance, on fait le point et on met en commun.

  | Semaine | Objectif |
  |---|---|
  | 1 | Données nettoyées (Python) |
  | 2 | Première version de la vue d'ensemble et de la vue détail (D3) |
  | 3 | Interactions et design |
  | 4 | Tests, corrections et mise en ligne sur GitHub Pages |

- **Choix techniques :** D3.js pour la visualisation, préparation des données en Python, site publié avec GitHub Pages.
- **Rôles :** chacune code et participe à la conception.

| | Ilicia | Yasmina |
|---|---|---|
| Nettoyage des données | ✔ | |
| Développement D3 | vue d'ensemble | vue détail |
| Design | | ✔ |
| Documentation | ✔ | ✔ |

## 6. Esquisses initiales

*Cliquer sur une image pour l'agrandir.*

### Étape 1 : questions et vote

<img src="images/ilicia-etape1.jpg" alt="Étape 1 – Ilicia" width="330"> <img src="images/yasmina-etape1.jpg" alt="Étape 1 – Yasmina" width="330">

<img src="images/yasmina-vote.jpg" alt="Vote et choix de la question" width="420">

### Étape 2 : brainstorming (10 idées)

<img src="images/ilicia-idees-1-2.jpg" alt="Idées 1 et 2 – Courbes d’insertion, barres triées" width="560">

<img src="images/ilicia-idees-3-4.jpg" alt="Idées 3 et 4 – Graphique en pente, carte de chaleur" width="560">

<img src="images/ilicia-idee-5.jpg" alt="Idée 5 – Petits multiples" width="270">

<img src="images/yasmina-idee-6.jpg" alt="Idée 6 – Course jusqu’à 70 %" width="420"> <img src="images/yasmina-idee-7.jpg" alt="Idée 7 – Nuage emploi stable × salaire" width="420">

<img src="images/yasmina-idees-8-9.jpg" alt="Idées 8 et 9" width="270"> <img src="images/yasmina-idee-10.jpg" alt="Idée 10" width="270">

### Étape 3 : esquisser les données

<img src="images/ilicia-etape3.jpg" alt="Étape 3 – Ce qu’on a, ce qu’on voudrait, ce qu’on peut calculer" width="330">

<img src="images/ilicia-etape3-conclusion.jpg" alt="Étape 3 – Conclusion" width="420">

### Étape 4 : Crazy 8s

<img src="images/ilicia-crazy8.jpg" alt="Crazy 8s – Ilicia" width="330"> <img src="images/yasmina-crazy8.jpg" alt="Crazy 8s – Yasmina" width="560">

### Étape 5 : les 3 idées retenues

<img src="images/yasmina-etape5.jpg" alt="Étape 5 – Raffiner" width="330">

- **A, vue détail :** la courbe de sa discipline, une discipline de comparaison, le seuil de 70 %, les autres disciplines en gris (tâches 1 et 2).
- **B, départ et arrivée :** un point à 6 mois et un point à 30 mois par discipline, avec la progression (tâche 3).
- **C, vue d'ensemble :** carte de chaleur des disciplines par délai, avec un contour sur les cases à 70 % ou plus (tâche 3).

Un clic sur une discipline dans B ou C ouvre la vue A.

**Maquettes A, B et C :**

<img src="images/yasmina-idee-A.jpg" alt="Idée A – Mon master : combien de temps pour un emploi stable ?" width="560">

<img src="images/yasmina-idee-B.jpg" alt="Idée B – D’où part chaque discipline et jusqu’où elle monte" width="560">

<img src="images/yasmina-idee-C.jpg" alt="Idée C – Vue d’ensemble : toutes les disciplines, tous les délais" width="330">
