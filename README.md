# Contrôle des vaccins du cheval

Petite application web qui vérifie si les vaccinations **grippe** et **rhinopneumonie** d'un cheval respectent le protocole obligatoire, à partir des dates d'injection.

## Fonctionnement

- Saisie en une seule liste : chaque date du carnet porte deux boutons Grippe et Rhino, cochés par défaut, puisque les deux vaccins sont souvent faits le même jour. Une date se tape au clavier (`100124` pour le 10/01/2024) et la touche Entrée passe à la ligne suivante.
- Le protocole applicable dépend de la date de primo-vaccination, c'est-à-dire de la date de la 2e injection.
- Chaque intervalle est contrôlé : conforme, trop tôt ou trop tard (avec le nombre de jours d'écart).
- En cas d'écart, l'application cherche une **reprise du protocole** : la première injection à partir de laquelle toute la suite est conforme compte comme nouvelle première injection, et les injections précédentes sont barrées.
- La prochaine échéance est indiquée.
- En haut de la page, un verdict d'ensemble : carnet en règle, pas encore autorisé à concourir (délai de 7 jours), défaut de vaccination ou absence de vaccination, avec le détail par vaccin.
- Le cheval peut concourir à partir du 8e jour suivant la 2e injection de la primo-vaccination ou une injection de rappel.
- « 5 à 6 mois » se compte en mois du calendrier. Rappel à 1 an : au plus tard à la même date l'année suivante.
- Date du contrôle modifiable (aujourd'hui par défaut), pour vérifier un carnet à la date où il a été présenté.
- Option pour un carnet qui commence par une attestation du vétérinaire (duplicata) : la première date compte comme un rappel d'un protocole en règle. Une attestation non reportée sur le document d'identification équivaut à un défaut de vaccination.
- Lecture de photos du carnet : uniquement dans la version artefact Claude (le bouton n'apparaît pas sur GitHub Pages). Les dates lues remplissent le carnet ; celles dont la lecture est incertaine sont signalées en orange.
- La page s'ouvre toujours vide : aucune date n'est conservée ni envoyée sur un serveur.
- Les règles appliquées sont dans l'onglet « Règles appliquées » (`#regles`), sous forme de frises, avec un choix Grippe ou Rhino.

## Protocoles appliqués

| Date de primo-vaccination (2e injection) | 1re → 2e injection | 2e injection → premier rappel | Entre chaque rappel |
|---|---|---|---|
| Grippe, avant le 01/01/2013 | 21 à 92 jours | 1 an maximum | 1 an maximum |
| Grippe, du 01/01/2013 au 31/12/2023 | 21 à 92 jours | 5 à 6 mois (mois du calendrier) | 1 an maximum |
| Grippe, à partir du 01/01/2024 | 21 à 60 jours | 120 à 180 jours | 1 an maximum |
| Rhinopneumonie, avant le 01/01/2024 | 21 à 92 jours | 1 an maximum | 1 an maximum |
| Rhinopneumonie, à partir du 01/01/2024 | 21 à 60 jours | 120 à 180 jours | 1 an maximum |

Source : [Règlement des compétitions FFE, dispositions générales](https://www.ffe.com/media/13278/download) (version juillet 2026), articles 1.6-3 et 1.8.B.3. Cet outil est une aide à la vérification : le règlement fait foi.

## Mise en ligne

Le site est un simple fichier `index.html`, publié avec GitHub Pages (branche `main`, dossier racine).
