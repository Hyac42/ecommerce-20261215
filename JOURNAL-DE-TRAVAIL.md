# Journal de travail : TD E-commerce FlightPHP

> Fichier à remplir **pendant** le TD (et non à la fin) et à rendre à la racine du dépôt Git, sous le nom `JOURNAL-DE-TRAVAIL.md`.
> Chaque ligne doit permettre d'identifier **qui** a fait **quoi**, **quand**, avec **quel commit** et **quel prompt**.
> Supprimer les lignes d'exemple (marquées *Exemple*) avant le rendu.

---

## 1. Identification

| Champ | Valeur |
|---|---|
| Promotion / groupe | 19/B |
| Date du TD |15/12/2026 |
| Dépôt Git (URL) | https://github.com/Hyac42/ecommerce-20261215.git |
| Branche rendue | `main` |
| Dernier commit rendu (hash) | |
| Lien vers le dépôt public ou accès donné à l'enseignant |https://github.com/Hyac42/ecommerce-20261215.git |

### Membres du groupe

| N° | Nom | Prénom | Numéro d'étudiant | E-mail | Identifiant Git (pseudo et e-mail des commits) |
|---|---|---|---|---|---|
| 1 | Ralison | Valimbavaka Hyacinth | ETU004881 | ralisonhyacinth@gmail.com | Hyac42 ralisonhyacinth@gmail.com|
| 2 | Randriamananjara | Dimbiniavo Fahendrena | ETU004856 | randriamananjarafahendrena@gmail.com | NiavoFah randriamananjarafahendrena@gmail.com|

> L'identifiant Git doit correspondre aux auteurs des commits (`git config user.name` et `git config user.email`). Chaque membre fait ses propres commits depuis son compte.

---

## 2. Répartition des tâches

Une ligne par étape du sujet. Le statut prend l'une des valeurs : `à faire`, `en cours`, `terminé`, `non fait`.

| Étape | Tâche | Responsable principal | Aide apportée par | Statut | Commits (hash courts) |
|---|---|---|---|---|---|
| 0 | Installation FlightPHP, layout, header, footer, chemins `/assets` |NiavoFah |chatgpt| `termine`| ef88530dbaff107207e558bcf5ed9b795d57cb83,e17d8fa953bc1526eeb81bfebcf53fbc0c39a1f0,4bff612e71bb2596491797603795ce3c2a8bba9f|
| 1 | Table `categorie`, menu issu de la base | Hyacinth | | `terminé` | `1eb5b51` |
| 1 | Table `categorie`, menu issu de la base | | | | |
| 2 | Table `produit`, liste des produits d'une catégorie | | | | |
| 3 | Fiche produit | | | | |
| 4 | Backoffice : ajout et liste | | | | |
| 5 | Backoffice : modification | | | | |
| 6 | Backoffice : suppression, photos multiples | | | | |
| 7 | CRUD catégorie, validations | | | | |

---

## 3. Journal chronologique

Une entrée par séance de travail et par personne. Écrire l'entrée au moment du travail.

| Date | Début | Fin | Auteur | Étape | Travail réalisé | Fichiers touchés | Commit(s) | Résultat (OK, partiel, bloqué) |
|---|---|---|---|---|---|---|---|---|
| *Exemple* 15/12/2026 | 08:30 | 09:10 | Prénom NOM | 1 | Création de `categorie`, fonction `liste_categories()`, menu en boucle | `sql/schema.sql`, `app/models/categorie.php`, `app/views/partials/header.php` | `a1b2c3d` | OK |

|15/12/2026 | 14:51 | 14:54 | RANDRIAMANANJARA Dimbiniavo Fahendrena| 0 | Installation de FlightPHP avec Composer | composer.json, composer.lock| ef88530dbaff107207e558bcf5ed9b795d57cb83| OK|
|15/12/2026 | 15:00|	15:30 |	RANDRIAMANANJARA Dimbiniavo Fahendrena | 0| Copie des ressources du template Hexashop dans `public/assets`| public/assets/| e17d8fa953bc1526eeb81bfebcf53fbc0c39a1f0| OK|
|15/12/2026 | 15:30|16:00 | 	RANDRIAMANANJARA Dimbiniavo Fahendrena| 0| Création de la structure MVC, des vues, du header, du footer et du layout |  `public/index.php`, `app/views/layout.php`, `app/views/home.php`, `app/views/partials/header.php`, `app/views/partials/footer.php` | 4bff612e71bb2596491797603795ce3c2a8bba9f| OK|
| 15/12/2026 | 16:10 | 16:33 | RALISON Valimbavaka Hyacinth | 1 | creation du fichier `data/shop.db`, creation de la table `categorie`, inserer les categories | `data/shop.db`, `sql/schema.sql` | `1eb5b51` | ok |
|15/12/2026 | | | | | | | | |

---

## 4. Journal des prompts (usage d'une IA)

Tout prompt envoyé à une IA (ChatGPT, Claude, Copilot, Gemini, etc.) est consigné ici, y compris les questions courtes. Le prompt est copié **tel quel**. Si aucune IA n'a été utilisée, l'écrire clairement : « Aucune IA utilisée ».

Un bloc par prompt. Copier le modèle.

### Prompt n° 1

- **Date et heure :** 
- **Auteur :** RANDRIAMANANJARA Dimbiniavo Fahendrena
- **Outil et modèle :** Chatgpt
- **Étape concernée :** 0
- **Objectif visé :**Présenter le sujet de l'examen et expliquer les consignes du professeur concernant Git et la documentation.

**Prompt envoyé :**

```text
c'est un examen pour moi et mon binôme en utilisant git, le prof nous demande de noter les étapes dans doc.md avec les prompts envoyés à l'IA, etc.
```

**Réponse de l'IA (résumé en 2 à 5 lignes) :**

> ...Analyse du sujet d'examen et des consignes du professeur.
Explication de l'organisation du travail avec Git et de la documentation des étapes.
Proposition d'une méthode pour enregistrer les prompts et les contributions de chaque membre

**Utilisation de la réponse :** `utilisée après modification` 

- **Modifications faites par l'étudiant et raison :**Adaptation des explications et des étapes selon la structure du projet et les consignes données par le professeur.
- **Vérification :**  Vérification de la structure du projet, des fichiers créés et des commits dans GitHub Desktop.
- **Fichier(s) et commit concernés :**ef88530dbaff107207e558bcf5ed9b795d57cb83,e17d8fa953bc1526eeb81bfebcf53fbc0c39a1f0,4bff612e71bb2596491797603795ce3c2a8bba9f
- **Explication personnelle :** Git permet d'enregistrer les changements du projet. Le journal permet de suivre les tâches réalisées pendant l'examen.

### Prompt n° 2

- **Date et heure :**
- **Auteur :**
- **Outil et modèle :**
- **Étape concernée :**
- **Objectif visé :**

**Prompt envoyé :**

```text
```

**Réponse de l'IA (résumé) :**

> ...

**Utilisation de la réponse :**

- **Modifications faites par l'étudiant et raison :**
- **Vérification :**
- **Fichier(s) et commit concernés :**
- **Explication personnelle :**

*(ajouter autant de blocs que nécessaire)*

### Récapitulatif des prompts

| N° | Auteur | Étape | Utilisation (telle quelle, modifiée, rejetée) | Commit |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |

---

## 5. Difficultés rencontrées

| Date | Auteur | Étape | Problème (message d'erreur exact) | Cause trouvée | Solution appliquée | Source utilisée (cours, documentation, IA, camarade) |
|---|---|---|---|---|---|---|
| | | | | | | |

---

## 6. Contribution et compréhension

### Contribution de chaque membre

Coller ici le résultat de la commande suivante, exécutée à la fin du TD :

```text
git shortlog -sne --all
```

| Membre | Nombre de commits | Part estimée du travail (%) | Parties réalisées |
|---|---|---|---|
| | | | |
| | | | |

### Questions de compréhension (réponses individuelles, 3 lignes maximum)

| Question | Réponse de l'étudiant 1 | Réponse de l'étudiant 2 |
|---|---|---|
| Pourquoi les chemins `assets/...` du template ont-ils été remplacés par `/assets/...` ? | | |
| Pourquoi utilise-t-on une requête préparée au lieu de concaténer l'identifiant dans le SQL ? | | |
| Pourquoi la suppression d'un produit passe-t-elle par POST et non par un lien simple ? | | |
| Quelle partie du code a été la plus difficile à écrire, et pourquoi ? | | |

---

## 7. Auto-évaluation

| Étape | Terminé (oui, partiel, non) | Reste à faire ou limites connues |
|---|---|---|
| 0 | | |
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |
| 6 | | |
| 7 | | |

---

## 8. Liste de contrôle avant rendu

- [ ] Le dépôt est accessible à l'enseignant (public ou accès accordé)
- [ ] Le lien du dépôt et le hash du dernier commit sont renseignés (section 1)
- [ ] Tous les membres ont des commits à leur nom
- [ ] Les messages de commit suivent le format `[etape-N] description courte`
- [ ] Le fichier `sql/schema.sql` crée la base et insère des données de test
- [ ] Le projet démarre avec `composer install` puis `php -S localhost:8000 -t public`
- [ ] Les sections 2, 3, 4 et 6 sont remplies
- [ ] Chaque prompt IA figure dans la section 4, avec son auteur
- [ ] Les lignes d'exemple ont été supprimées

