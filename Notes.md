## MED-101 — Exécution des tests en local

* **Ce que j'ai trouvé :** Sur 17 tests unitaires (4 classes), 14 passent et 3 échouent dans `ServiceEmpruntTest` (`un_dvd...`, `une_bd...`, `un_livre...`), tandis que les 3 tests d'intégration (`*IT.java`) sont ignorés (`Skipped: 3`).
* **Ce que j'ai changé :** Aucun code modifié (ticket d'observation et de diagnostic).
* **Pourquoi / Ce qui m'a surpris :** Les 3 tests échouent uniquement parce que nous sommes **lundi** (30/11/2026) : ajouter 7, 14 ou 21 jours retombe un lundi, que le service reporte au mardi, contrairement au test. Les tests d'intégration sont ignorés via `@EnabledIfEnvironmentVariable` (`MEDIATHEQUE_DB_URL`) en l'absence de base PostgreSQL locale.

## MED-102 — CI GitHub Actions et sensibilité à la casse

* **Ce que j'ai trouvé :** Sur Ubuntu, `GrilleTarifaireTest` échoue (`Configuration introuvable dans le classpath : /penalites.properties`) car le fichier dans `src/main/resources/` comportait une majuscule.
* **Ce que j'ai changé :** Ajout du workflow `.github/workflows/ci.yml` (Java 21 Temurin sur `ubuntu-latest`) et renommage du fichier en minuscules (`penalites.properties`) en deux étapes via `git mv` et un fichier temporaire.
* **Pourquoi / Ce qui m'a surpris :** Windows étant insensible à la casse, le bug passait inaperçu en local depuis juin et Git ignorait un simple renommage de majuscule sans passer par un nom intermédiaire.


## MED-103 — Suppression des tests flaky avec java.time.Clock

* **Ce que j'ai trouvé :** `ServiceEmprunt` utilisait `LocalDate.now()`, ce qui faisait échouer les 3 tests de durée tous les dimanches et lundis (les durées de 7, 14 et 21 jours retombant sur un jour de fermeture reporté au mardi).
* **Ce que j'ai changé :** Injection d'une `java.time.Clock` dans `ServiceEmprunt` (avec `Clock.systemDefaultZone()` par défaut), utilisation d'une `Clock.fixed` sur un jeudi dans `ServiceEmpruntTest`, et ajout d'un test dédié pour un emprunt effectué un lundi.
* **Pourquoi / Ce qui m'a surpris :** Le comportement métier était déjà bon, mais l'appel direct à l'horloge système rendait les tests non déterministes selon le jour de la semaine.


## MED-104 — Tests d'intégration en CI avec PostgreSQL 17

* **Ce que j'ai trouvé :** Les tests d'intégration (`*IT.java`) sont conditionnés par la variable `MEDIATHEQUE_DB_URL` et nécessitent une instance PostgreSQL 17 active.
* **Ce que j'ai changé :** Ajout du job `tests-integration` dans `ci.yml` dépendant de `tests-unitaires` (`needs`), avec un conteneur de service `postgres:17` équipé d'un health check `pg_isready`, et exécution via `./mvnw -B verify -DskipUTs`.
* **Pourquoi / Ce qui m'a surpris :** Tester contre un vrai PostgreSQL garantit la fidélité SQL par rapport à la production. En revanche, si `MEDIATHEQUE_DB_URL` est supprimée par erreur, les tests passent en `Skipped` et le job reste vert sans alerter.

## MED-105 — Quality gate sécurité Trivy et protection de main

* **Ce que j'ai trouvé :** Trivy a détecté la faille critique **CVE-2022-42889** (*Text4Shell*) sur `commons-text:1.9` (exposé via l'interpolation de chaînes si des données externes passent dans `StringSubstitutor`).
* **Ce que j'ai changé :** Ajout du job `securite` avec `trivy-action` (épinglée par SHA de commit), montée de `commons-text` vers `1.10.0` dans `pom.xml`, et activation d'un *branch ruleset* sur `main` exigeant une PR et les checks au vert.
* **Pourquoi / Ce qui m'a surpris :** Sans protection de branche, une CI rouge reste purement informative et n'empêche pas de merger du code cassé ou vulnérable sur `main`.

![Preuve blocage merge PR rouge](docs/preuve-ruleset.png)

## MED-106 — Cache Maven et matrice multi-OS (Ubuntu & Windows)

* **Ce que j'ai trouvé :** Sans cache, chaque exécution retéléchargeait toutes les dépendances depuis Maven Central, et la CI ne couvrait que Linux (`ubuntu-latest`).
* **Ce que j'ai changé :** Ajout de `cache: 'maven'` sur `actions/setup-java` et configuration d'une matrice `os: [ubuntu-latest, windows-latest]` avec `fail-fast: false` sur `tests-unitaires`.
* **Pourquoi / Ce qui m'a surpris :** Accélérer les retours développeurs tout en vérifiant les deux OS de l'équipe, sachant qu'une CI uniquement Windows n'aurait jamais détecté le bug de casse de MED-102.