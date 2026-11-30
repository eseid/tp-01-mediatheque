# MED-101

## Tests unitaires lancés
- `fr.tilleuls.mediatheque.emprunt.ServiceEmpruntTest` : **9 tests** (6 verts, 3 rouges)
- `fr.tilleuls.mediatheque.penalite.CalculateurPenalitesTest` : **5 tests** (5 verts)
- `fr.tilleuls.mediatheque.penalite.GrilleTarifaireTest` : **2 tests** (2 verts)
- `fr.tilleuls.mediatheque.relance.LettreRelanceTest` : **1 test** (1 vert)

## Tests d'intégration

- Les tests ne s'executent pas car les classes portent annotation `@EnabledIfEnvironmentVariable(named = "MEDIATHEQUE_DB_URL", matches = ".+")`
et JUnit les désactives car pas de postgreSQL