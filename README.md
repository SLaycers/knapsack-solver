# Solveur de sac à dos

Solveur web interactif pour le **problème du sac à dos**

## Présentation

Application web autonome, 100 % front-end (un seul fichier HTML), qui résout n'importe quelle instance du problème du sac à dos et permet de comparer les résultats de cinq algorithmes différents. Aucune installation, aucune dépendance, aucune donnée envoyée sur un serveur : tout s'exécute dans le navigateur.

## Fonctionnalités

### Quatre variantes du problème supportées

- **0/1 (binaire)** — chaque objet est pris une fois ou laissé
- **Borné (entiers)** — chaque objet a un stock maximum, on peut prendre 0, 1, 2… jusqu'au stock
- **Non borné** — stock infini, on peut prendre autant d'exemplaires qu'on veut
- **Fractionnel** — on peut prendre des fractions d'objet

### Cinq algorithmes au choix

- **Algorithme génétique (AG)** — métaheuristique évolutionniste, toutes variantes
- **Programmation dynamique (DP)** — méthode exacte, variantes entières
- **Branch & Bound (B&B)** — méthode exacte avec borne LP, variantes entières
- **Glouton** — méthode rapide approchée, toutes variantes (exact pour le fractionnel)
- **Force brute** — énumération exhaustive, toutes variantes, limitée à 22 objets

### Interface adaptative

- Libellés et unités personnalisables (« Poids (kg) » → « Durée (h) », « Budget (€) »…)
- Le catalogue et les résultats s'adaptent automatiquement au vocabulaire choisi
- Détail des calculs dépliable pour chaque solution trouvée

## Utilisation

1. **Choisir la variante** du problème (0/1, borné, non borné, fractionnel)
2. **Définir les unités et libellés** (ex : poids en kg, valeur en euros, ou durée en heures, score en points)
3. **Remplir le catalogue** des objets avec leurs grandeurs respectives
4. **Sélectionner les algorithmes** à comparer
5. **Lancer** la résolution et comparer les résultats

### Exemple — sac de tennis de Vlad

Variante : **Borné**
Capacité : **10 kg**

| Objet | Poids | Valeur | Stock |
|-------|------:|-------:|------:|
| Raquette | 0,30 kg | 300 € | 1 |
| Balles « match » | 0,35 kg | 12 € | 5 |
| Balles « entraînement » | 0,35 kg | 10 € | 5 |
| Gourde 2L | 2,00 kg | 5 € | 3 |
| Grip (x3) | 0,05 kg | 15 € | 10 |
| Serviette | 0,30 kg | 25 € | 4 |

Solution optimale : **670 €** avec `[1, 5, 5, 2, 10, 4]` (tous les algorithmes convergent vers cette valeur).

## Détails techniques

- **Fichier unique** : `index.html` (~75 Ko)
- **Aucune dépendance externe** : pas de CDN, pas de framework, pas de backend
- **100 % local** : aucune donnée ne quitte votre navigateur
- **Compatible** avec tous les navigateurs modernes

### Garde-fous

- DP limitée à 50 millions de cellules (évite les freezes mémoire)
- Force brute limitée à 22 objets (évite les explosions combinatoires)
- B&B limité à 5 millions d'itérations

## Contexte

Développé dans le cadre du cours IRA5 semestre 9, pour un dossier sur les algorithmes génétiques appliqués au problème du sac à dos en nombres entiers.

**Auteurs** : PAPILLON Robin, CHARLES Romain, LARDAIS Benjamin

## Licence

Projet pédagogique, utilisation libre dans un cadre éducatif.
