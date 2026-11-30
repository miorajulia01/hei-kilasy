# JOURNAL IA — TD3

## TD3 — Échange 1

**Demande :** Analyser la consigne TD3 avant de modifier quoi que ce soit.

**Proposition :** Lecture du schéma, des données de démonstration, du contrôleur d'exercice, du contrôleur de soumission, du modèle `Exercise`, du relevé `GradeReport` et de l'export `CsvExport`.

**Décision :** Gardé.

**Pourquoi :** La notation de TD1 et les notifications de TD2 sont déjà en place. Il fallait identifier où ajouter la durée et le chrono sans réorganiser le projet.

**Vérification :** La liste des fichiers concernés a été dressée avant toute modification.

## TD3 — Échange 2

**Demande :** Comprendre l'avertissement sur `schema.sql` et la commande `docker compose down` puis `docker compose up -d`.

**Proposition :** Modifier le schéma existant puis reconstruire la base, au lieu d'espérer que `CREATE TABLE IF NOT EXISTS` modifie une table déjà présente.

**Décision :** Gardé.

**Pourquoi :** La consigne précise elle-même que les scripts SQL n'altèrent pas une table existante.

**Vérification :** `\d exercise` et `\d exercise_start` en `psql` confirment, après redémarrage de Docker et de l'application, que `deadline` est nullable, que `duration_minutes` existe et que la table `exercise_start` est créée.

## TD3 — Échange 3

**Demande :** Préciser quels fichiers sont modifiés et rappeler qu'il ne faut pas réécrire le projet.

**Proposition :** Rester sur huit fichiers existants, avec des ajouts et quelques garde-fous, sans classe Java ni dossier nouveau.

**Décision :** Gardé.

**Pourquoi :** Rendre `deadline` nullable et ajouter une durée impose de toucher au schéma et aux lectures de date, mais pas aux classes ni à leur organisation.

**Vérification :** `git status --short` ne montre que les fichiers annoncés.

## TD3 — Échange 4

**Demande :** Respecter les points de validation : premier `started_at` conservé, refus à la fin de durée, `studentId` cohérent, persistance SQL, TD1 et TD2 intacts.

**Proposition :** `ON CONFLICT DO NOTHING` puis relecture du `started_at`, comparaison stricte `!now.isBefore(fin)`, vérification de l'existence de l'étudiant et vérification des notes connues.

**Décision :** Gardé.

**Pourquoi :** Ces choix répondent aux exigences sans changer la logique de notation ni les notifications.

**Vérification :** Deux appels `/start` renvoient le même `started_at` ; une soumission six minutes après la fin est refusée en 422 ; une soumission quatre minutes après le début est acceptée ; les notes de TD1 et le log `[SMS]` de TD2 sont toujours présents.

## TD3 — Échange 5

**Demande :** Corriger un plantage découvert pendant les tests du relevé.

**Proposition :** Ajouter `deadline != null &&` dans la branche « non rendu » de `GradeReport.java`.

**Décision :** Gardé.

**Pourquoi :** Un exercice minuté sans échéance et non rendu provoquait une `NullPointerException` sur `deadline.isBefore(...)`.

**Vérification :** Le relevé renvoie de nouveau un 200 avec `durationMinutes` et `timeUsedMinutes` pour les exercices minutés.

## TD3 — Implémentation

- `schema.sql` : `deadline` nullable, colonne `duration_minutes`, table `exercise_start` avec clé primaire `(exercise_id, student_id)`.
- `data.sql` : durées de 30 et 45 minutes sur les exercices 4 et 5, les autres restant sans durée.
- `Exercise.java` : champ `Integer durationMinutes` et ses accesseurs.
- `ExerciseController.java` : lecture de la durée, création avec durée à la place de l'échéance, endpoint `POST /exercises/{id}/start`.
- `SubmissionController.java` : refus 422 hors délai ou sans démarrage, garde-fous sur `deadline` absent.
- `GradeReport.java` : jointure avec `exercise_start`, champ `timeUsedMinutes`, garde-fous sur `deadline` absent.
- `CsvExport.java` : garde-fou sur `deadline` absent et cellule d'échéance vide pour les exercices sans date.
- `JOURNAL-IA.md` : journal TD3 seul.

## TD3 — Bilan

- **Fichiers concernés :** `schema.sql`, `data.sql`, `Exercise.java`, `ExerciseController.java`, `SubmissionController.java`, `GradeReport.java`, `CsvExport.java` et `JOURNAL-IA.md`.
- Aucune réorganisation, aucune classe Java ni aucun dossier nouveau.
- Critères TD3 vérifiés : exercice créé avec une durée seule, démarrage idempotent, refus 422 avec message explicite, exercices sans durée inchangés, pénalité de TD1 conservée sur un exercice ayant les deux, temps utilisé affiché dans le relevé.
- Le refus à l'instant exact repose sur la comparaison stricte `!now.isBefore(fin)` ; le test a couvert un envoi accepté avant la borne et refusé juste après, pas un test à la microseconde près.
- `studentId` est vérifié par son existence et sa cohérence entre `/start` et la soumission ; l'absence d'authentification dans le projet empêche de prouver l'identité réelle de l'appelant.
- TD1 et TD2 préservés : notes 14.4 / 11.2 / 8 / 12, Emma 13,8, email dans Mailpit et log `[SMS] 14,4/20.`.
