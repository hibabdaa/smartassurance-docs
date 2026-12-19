Lis AGENTS.md à la racine. Respecte les invariants durs.

TÂCHE : créer la page Factures et ses tests.

1. src/pages/Factures.jsx :
    - GET /api/factures via Axios au montage
    - Tableau : reference, montantHt, montantTtc, statut, actions
    - Actions selon statut :
        * BROUILLON → bouton "Émettre" (PATCH /api/factures/{id}/emettre)
        * EMISE → bouton "Payer" (PATCH /api/factures/{id}/payer)
        * BROUILLON ou EMISE → bouton "Annuler" (PATCH .../annuler)
    - Toast pour succès/erreur, ConfirmModal avant annulation
    - État loading

2. Ajouter route /factures dans src/App.jsx (ProtectedRoute)

3. src/pages/Factures.test.jsx :
    - Mock Axios (vi.mock('axios'))
    - Test rendu tableau
    - Test clic "Émettre" appelle le bon PATCH
    - Test clic "Annuler" ouvre ConfirmModal puis appelle PATCH
    - Test erreur affiche Toast

VÉRIFICATION : npm test et npm run lint doivent passer.