Lis AGENTS.md à la racine du dépôt. Respecte TOUS les invariants durs.

TÂCHE : implémenter complètement le module Facture.

1. Créer entity/enums/StatutFacture.java :
   BROUILLON, EMISE, PAYEE, ANNULEE

2. Créer entity/Facture.java :
    - id (Long, @Id @GeneratedValue)
    - reference (String, unique)
    - montantHt (BigDecimal)
    - tauxTva (BigDecimal)
    - montantTtc (BigDecimal) — calculé côté serveur
    - statut (StatutFacture, défaut BROUILLON)
    - dateCreation (LocalDateTime)
    - dateEmission (LocalDateTime, nullable)
    - datePaiement (LocalDateTime, nullable)
    - clientId (Long)

3. Créer repository/FactureRepository.java (JpaRepository<Facture, Long>)

4. Créer dto/FactureRequest.java avec @Valid :
    - reference (@NotBlank)
    - montantHt (@NotNull @Positive)
    - tauxTva (@NotNull @PositiveOrZero)
    - clientId (@NotNull)

   Créer dto/FactureResponse.java avec tous les champs.

5. Créer service/FactureService.java :
    - create(FactureRequest) : calcule montantTtc = montantHt * (1 + tauxTva / 100),
      statut = BROUILLON, sauvegarde, retourne FactureResponse
    - emettre(Long id) : BROUILLON → EMISE, dateEmission = now(),
      sinon IllegalStateException
    - payer(Long id) : EMISE → PAYEE, datePaiement = now(),
      sinon IllegalStateException
    - annuler(Long id) : BROUILLON ou EMISE → ANNULEE,
      sinon IllegalStateException
    - findAll(), findById(Long)

6. Créer api/controller/FactureApiController.java :
   @RestController @RequestMapping("/api/factures")
    - POST / (201)
    - GET /
    - GET /{id}
    - PATCH /{id}/emettre
    - PATCH /{id}/payer
    - PATCH /{id}/annuler
      @Valid sur le corps de requête.

7. Créer src/test/java/com/smartassurance/service/FactureServiceTest.java
   (JUnit 5 + Mockito, mock FactureRepository) avec 8 cas :
   a) create() calcule montantTtc (1000 HT + 20% = 1200 TTC)
   b) emettre() depuis BROUILLON réussit
   c) emettre() depuis EMISE lève IllegalStateException
   d) payer() depuis EMISE réussit
   e) payer() depuis BROUILLON lève IllegalStateException
   f) annuler() depuis BROUILLON réussit
   g) annuler() depuis EMISE réussit
   h) annuler() depuis PAYEE lève IllegalStateException

VÉRIFICATION : exécute .\mvnw.cmd test et confirme que TOUS les tests passent.
Si ScoreServiceTest échoue (ScoreService manquant), signale-le — ne supprime pas le test sans demander.