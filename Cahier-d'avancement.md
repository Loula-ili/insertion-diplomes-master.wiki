# Cahier d'avancement

Groupe : Ilicia, Yasmina

## 13/11 – Lancement du projet
- Constitution du groupe.

## Fin novembre – Choix du sujet 
- Sujet : que deviennent les diplômés de master ? Vitesse d'accès à un emploi stable selon les disciplines.
- Jeux de données repérés : InserSup (MESR-SIES) et enquête Insertion professionnelle des diplômés de Master (MESR).

## 28/11 → 01/12 – Activités de cadrage sur papier
- Étape 1 : chacune a écrit ses questions « Comment pourrait-on… ? », vote (3 votes chacune). Question retenue : comparer la vitesse d'accès à un emploi stable selon les disciplines.
- Étape 2 : 10 idées de visualisation (5 chacune).
- Étape 3 : inventaire des données (ce qu'on a, ce qu'on voudrait, ce qu'on peut calculer).
- Étape 4 : Crazy 8s, 8 variantes chacune des courbes d'insertion.
- Étape 5 : 3 idées retenues : A (vue détail), B (départ et arrivée), C (carte de chaleur).

## 01/12 – Dépôt GitHub créé, sujet validé

## 08/12 → 13/12 – Document de cadrage
- Publié sur le Wiki, avec les esquisses scannées et les maquettes A, B et C.
- Vérification de la définition de l'« emploi stable » dans la note méthodologique InserSup : part des CDI et des emplois de la fonction publique parmi les diplômés salariés.

## 16/12 – Retours du prof 
- Être plus granulaires : comparer les grands domaines ne suffit pas. Un étudiant de licence informatique veut comparer les masters et les parcours de sa spécialité.
- Garder A, B et C, et ajouter des petits multiples.
- Aller jusqu'au niveau des parcours, au moins pour l'informatique (ID3D, Data Science, IA…), avec les données du Hcéres ou de la scolarité.
- Le document de cadrage n'a pas besoin d'être modifié : on passe au code.

## 17/12 – Nouvelle organisation et étape 0
- Navigation en profondeur décidée : domaines → masters du domaine (petits multiples) → parcours du master Informatique → vue détail.
- Bouton d'indicateur (emploi stable / emploi salarié / salaire), car en informatique l'emploi stable dépasse 85 % dès 6 mois pour presque tous les masters.
- Création du squelette du projet: structure des fichiers, contrat des événements entre les vues, format des données. Une branche par personne (ilicia, yasmina), une issue GitHub par tâche, avec des milestones (06/01, 15/01, 22/01).

## 18/12 – Données (issue #3, Ilicia)
- Script scripts/prepare_data.py : 313 masters de la promotion 2022 (édition InserSup 2026_S2), 4 domaines avec des moyennes pondérées par le nombre de sortants.
- On garde la promo 2022 seule ; pour les petites formations, InserSup regroupe 2021 et 2022 (champ « promos »).
- Les valeurs « nd » (moins de 20 diplômés) deviennent null : 24 masters n'ont aucune valeur.
- Limite : le salaire d'un domaine est une moyenne des salaires médians des formations, donc une approximation.

## 18/12 – Peer-review (issue #1, Yasmina)
- [À compléter par Yasmina : groupe relu, principales remarques, lien vers la peer-review.]

## 18/12 → 24/12 – Mail à la scolarité (issue #2) : abandonné
- Nous avons demandé à la scolarité les statistiques d'insertion du master Informatique par parcours, sans réponse.
- Remplacé par des sources publiques (voir le niveau 3, issue #11).

## 18/12 – Niveau 1 : les 4 domaines (issue #4, Ilicia)
- Un petit graphique par domaine (courbe de 6 à 30 mois), tous à la même échelle (0 à 100 %) pour pouvoir les comparer, avec le seuil de 70 % en pointillés.
- Bouton d'indicateur : emploi stable, emploi salarié ou salaire. Le salaire n'existe qu'à 18 mois : il est affiché en chiffre et en barre plutôt qu'en courbe.
- Un clic sur un domaine ouvre ses masters.

## 18/12 – Petits multiples, niveaux 2 et 3 (issue #5, Ilicia)
- Niveau 2 : un mini-graphique par master du domaine choisi, à la même échelle, trié du plus grand au plus petit effectif. On affiche 12 masters, puis un bouton « voir plus » (il y a 106 masters en STS).
- Avertissement pour les masters de moins de 50 diplômés ; case grisée « données non diffusées » pour les masters sans aucune valeur.
- Info-bulle au survol avec la valeur exacte.
- Réponse au retour du prof : les petits multiples permettent de comparer beaucoup de masters sans que les courbes se mélangent.

## 24/12 – Vue C : carte de chaleur (issue #10, Ilicia)
- Pour le domaine choisi : une ligne par master, une colonne par délai (6 à 30 mois).
- Une seule couleur, du clair (faible) au foncé (élevé), avec la valeur écrite dans chaque case et un contour sur les cases à 70 % ou plus.
- Un clic sur une ligne ouvre le détail du master.

## 24/12 – Niveau 3 : le master Informatique en détail (issue #11, Ilicia)
- InserSup ne descend pas au niveau des parcours, et la scolarité n'a pas répondu. Nous utilisons donc deux sources publiques :
  - InserSup au niveau des établissements : le master Informatique dans 41 établissements (promo 2022, au moins 30 diplômés), en petits multiples, avec Lyon 1 mise en avant ;
  - la fiche publique de l'OVE Lyon 1 (« Le devenir des diplômés de Master 2020 », à 30 mois) : les 6 parcours du master Informatique et leurs effectifs (Data science, ID3D, Informatique fondamentale, Intelligence artificielle, Systèmes réseaux infra virtuelles, Technologie de l'information et web), et les résultats de la mention (93,4 % en emploi hors poursuite d'études, 88,7 % en CDI, salaire médian de 2 400 €, 70,4 % travaillent en Auvergne-Rhône-Alpes).
- Les données fictives des parcours sont supprimées.
- Limites : la fiche OVE donne les effectifs par parcours, mais pas les résultats par parcours. Les deux sources ne se comparent pas directement : promo 2020 contre promo 2022, et le CDI de l'OVE est compté parmi les diplômés en emploi, alors que l'emploi stable d'InserSup est compté parmi les salariés.

## 25/12 – Vue A, vue B, navigation et fiche Hcéres (issues #7, #8, #9, #12, Yasmina)
- Vue A : la courbe du master choisi en grand, avec le seuil de 70 % et le premier délai où il est atteint, la moyenne du domaine en pointillés et un menu pour comparer avec un autre master. Le salaire n'existe qu'à 18 mois, il est affiché en barres.
- Vue B : pour chaque master, un trait relie la valeur à 6 mois et celle à 30 mois, et les masters sont triés par progression. Ceux de moins de 50 diplômés sont cachés, une case permet de les afficher.
- Navigation : fil d'Ariane avec le nom complet du domaine, une seule barre pour l'indicateur et la vue, et un avertissement quand le master a moins de 50 diplômés.
- Fiche Hcéres sous la vue A pour le master Informatique de Lyon 1 (campagne 2019-2020). Elle ne concerne que Lyon 1, alors que les courbes sont nationales.

## Où en sont les retours du prof (24/12)
- Plus de profondeur : domaines → masters → master Informatique par établissement. Fait.
- Petits multiples : niveaux 2 et 3. Fait.
- Garder A, B et C : C fait ; A et B en cours (Yasmina, #8 et #9).
- Au moins l'informatique : niveau 3 avec la fiche des parcours de Lyon 1. Fait.
- Hcéres : fiche dans la vue A, en cours (Yasmina, #12).
- Scolarité : remplacée par les fiches publiques de l'OVE Lyon 1.
