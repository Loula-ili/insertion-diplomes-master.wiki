# Cahier d'avancement

Groupe : Ilicia, Yasmina

## 13/11 – Lancement du projet
- Constitution du groupe.

## Fin novembre – Choix du sujet [à vérifier]
- Sujet : que deviennent les diplômés de master ? Vitesse d'accès à un emploi stable selon les disciplines.
- Jeux de données repérés : InserSup (MESR-SIES) et enquête Insertion professionnelle des diplômés de Master (MESR).

## 28/11 → 01/12 – Activités de cadrage sur papier
- Étape 1 : chacune a écrit ses questions « Comment pourrait-on… ? », vote (3 votes chacune). Question retenue : comparer la vitesse d'accès à un emploi stable selon les disciplines.
- Étape 2 : 10 idées de visualisation (5 chacune).
- Étape 3 : inventaire des données (ce qu'on a, ce qu'on voudrait, ce qu'on peut calculer).
- Étape 4 : Crazy 8s, 8 variantes chacune des courbes d'insertion.
- Étape 5 : 3 idées retenues : A (vue détail), B (départ et arrivée), C (carte de chaleur).

## 01/12 – Dépôt GitHub créé, sujet validé [à vérifier]

## 08/12 → 13/12 – Document de cadrage
- Publié sur le Wiki, avec les esquisses scannées et les maquettes A, B et C.
- Vérification de la définition de l'« emploi stable » dans la note méthodologique InserSup : part des CDI et des emplois de la fonction publique parmi les diplômés salariés.

## 16/12 – Retours du prof [à vérifier]
- Être plus granulaires : comparer les grands domaines ne suffit pas. Un étudiant de licence informatique veut comparer les masters et les parcours de sa spécialité.
- Garder A, B et C, et ajouter des petits multiples.
- Aller jusqu'au niveau des parcours, au moins pour l'informatique (ID3D, Data Science, IA…), avec les données du Hcéres ou de la scolarité.
- Le document de cadrage n'a pas besoin d'être modifié : on passe au code.

## 17/12 – Nouvelle organisation et étape 0
- Navigation en profondeur décidée : domaines → masters du domaine (petits multiples) → parcours du master Informatique → vue détail.
- Bouton d'indicateur (emploi stable / emploi salarié / salaire), car en informatique l'emploi stable dépasse 85 % dès 6 mois pour presque tous les masters.
- Création du squelette du projet avec l'aide de Claude : structure des fichiers, contrat des événements entre les vues, format des données. Une branche par personne (ilicia, yasmina), une issue GitHub par tâche, avec des milestones (06/01, 15/01, 22/01).

## 18/12 – Données (issue #3, Ilicia)
- Script scripts/prepare_data.py : 313 masters de la promotion 2022 (édition InserSup 2026_S2), 4 domaines avec des moyennes pondérées par le nombre de sortants.
- On garde la promo 2022 seule ; pour les petites formations, InserSup regroupe 2021 et 2022 (champ « promos »).
- Les valeurs « nd » (moins de 20 diplômés) deviennent null : 24 masters n'ont aucune valeur.
- Limite : le salaire d'un domaine est une moyenne des salaires médians des formations, donc une approximation.

## 18/12 – Peer-review et mail à la scolarité (issues #1 et #2, Yasmina)
- [À compléter par Yasmina]