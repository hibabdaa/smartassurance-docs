# SmartAssurance - Documentation Globale

Projet PFA (5DSIM G3 - EMSI) : Plateforme intelligente de gestion des demandes de remboursement avec détection automatique de fraude.

## 👥 Équipe
- BDAA Hiba
- TEMRI Sondous
- Encadré par : Pr. Wahid Said — 2025/2026

## 🏗️ Architecture globale
Le projet est divisé en 3 dépôts :
- **smartassurance-backend** : API REST Spring Boot (Java 17) + base MySQL
- **smartassurance-frontend** : Interface React + Vite
- **smartassurance-docs** : Documentation, UML, scripts SQL, rapport

## Preuve d'utilisation des agents IA

### Rôles des agents
- **Agent Backend** : génère entités, DTO, services, contrôleurs et tests
  en respectant AGENTS.md (couches, @Valid, tests obligatoires).
- **Agent Frontend** : génère pages React et tests Vitest en respectant
  AGENTS.md (Axios, ProtectedRoute, Toast, tests co-localisés).

### Prompts utilisés
Voir docs/agents/prompts/ :
- backend-facture-module.md
- frontend-factures-page.md

### Commits générés
(voir docs/agents/preuve-execution.md)

### Résultats
- .\mvnw.cmd test : tous les tests passent
- npm test : tous les tests passent
- SonarCloud : Quality Gate PASS (couverture inchangée à 0 %, JaCoCo non branché)