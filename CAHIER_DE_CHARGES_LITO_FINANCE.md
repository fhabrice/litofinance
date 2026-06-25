# Cahier des charges technique et fonctionnel — LITO FINANCE

## 1. Présentation du projet
Contexte

Dans de nombreux pays africains (ex. RDC), les entrepreneurs et MPME ont des difficultés d'accès au financement formel. LITO FINANCE propose une solution digitale pour financer le fonds de roulement via des processus simplifiés et une évaluation de crédit automatisée.

Solution proposée

Plateforme web + API backend + application mobile (priorité Android) permettant aux entrepreneurs de créer un profil, soumettre des demandes, recevoir un scoring, obtenir un décaissement et rembourser via Mobile Money ou agents terrain.

## 2. Objectifs
- **Principal**: Financer le fonds de roulement des entrepreneurs et MPME.
- **Spécifiques**: digitaliser les demandes, accélérer le traitement, améliorer la gestion des remboursements, réduire le risque et produire des statistiques.

## 3. Produits financiers (Paramètres)
- **LITO START**: 100–500 USD, 30 jours, frais dossier 1%, taux 7%.
- **LITO BIZ**: 500–1 000 USD, 60 jours, frais 1%, taux 6%.
- **LITO GROW**: 1 000–5 000 USD, 90–180 jours, frais 1%, taux 5%.

## 4. Utilisateurs et rôles
- **Entrepreneurs**: inscription, profil entreprise, demande crédit, consultation, remboursement.
- **Agents terrain**: vérification, collecte, suivi des remboursements.
- **Analystes crédit**: analyse et décision (validation/rejet).
- **Administrateurs**: gestion utilisateurs, produits, supervision, rapports.

## 5. Modules fonctionnels

**Module 1 — Gestion des utilisateurs**
- Inscription, authentification (OTP SMS, mot de passe), gestion de rôles et profils.

**Module 2 — Profil entrepreneurial**
- Données: nom entreprise, secteur, ancienneté, CA estimé, employés, photos, localisation GPS.

**Module 3 — Demande de financement**
- Workflow: choix produit → montant → validation → soumission.

**Module 4 — Scoring de crédit**
- Critères: ancienneté, historique crédits/remboursements, volume d'activité, validation agent.
- Génération d'un score automatique et justification (features utilisées).

**Module 5 — Gestion des crédits**
- Génération du contrat, calcul intérêts, frais, échéancier amorti simple (ou annuités selon produit).

**Module 6 — Décaissement**
- Modes: Mobile Money, virement bancaire.
- Enregistrer montant, date, statut et preuve si applicable.

**Module 7 — Remboursement**
- Gestion d'échéances, enregistrement paiements, suivi retards et pénalités configurables.

**Module 8 — Tableau de bord entrepreneur**
- Vue crédits en cours, montant restant, échéancier, historique paiements, score.

**Module 9 — Tableau de bord administrateur**
- Gestion utilisateurs, validation crédits, suivi remboursements, KPI et exports.

## 6. Architecture technique
- **Frontend mobile**: Flutter (recommandé) ou React Native — priorité Android.
- **Backend**: Django (ou Node.js/Laravel) — API RESTful (JSON), authentification JWT/Token pour mobile.
- **Base de données**: PostgreSQL (ou MySQL).
- **Stockage fichiers**: S3-compatible ou stockage local pour MVP.
- **Hébergement**: VPS / cloud (Heroku, AWS, DigitalOcean) selon budget.

## 7. Schéma de données (principaux modèles)
- `User` (extends AbstractUser): role, phone, is_verified
- `Entreprise`: user(FK), nom, secteur, ancienneté, ca_estime, nb_employes, photos, location(lat,lng)
- `ProduitFinance`: code, nom, min_amount, max_amount, duration_days, fee_pct, interest_pct
- `DemandeCredit`: entreprise(FK), produit(FK), montant, statut, score, created_at
- `Credit`: demande(FK), montant, interest, fees, disbursement_date, status
- `Echeance` (installment): credit(FK), due_date, amount, paid_amount, status
- `Paiement`: echeance(FK)/credit(FK), amount, method, timestamp, agent(FK/null)

## 8. Sécurité
- OTP SMS pour vérification et login.
- Chiffrement des données sensibles en base (ex: PII) et TLS en transit.
- RBAC (rôles et permissions) pour actions critiques.
- Journalisation des activités (audit log).

## 9. Intégrations externes
- Fournisseur SMS pour OTP (Twilio, Africa's Talking, etc.).
- Intégration Mobile Money (APIs Orange Money, Airtel Money, M-Pesa selon pays).
- Service de géolocalisation (Google Maps API ou alternatives open-source).

## 10. Reporting & KPI
- Nombre d'entrepreneurs financés, volume total de crédits, taux de remboursement, taux de défaut, délai moyen de décaissement.
- Exports CSV/Excel pour analyses.

## 11. Roadmap technique (phases)
- **Phase 1 (MVP)**: inscription, profil entreprise, demande crédit, gestion crédits basique, dashboard entrepreneur.
- **Phase 2**: scoring automatisé, intégration Mobile Money, tableau admin, notifications.
- **Phase 3**: analytics avancés, scoring IA, expansion multi-pays, amélioration UX.

## 12. Livrables
- API backend documentée (OpenAPI/Swagger).
- Application mobile (APK) et code source.
- Panneau d'administration web.
- Schéma BD et scripts de déploiement.
- Documentation technique et guide d'intégration (SMS, MM APIs).

## 13. Critères d'acceptation
- Flux d'inscription et OTP fonctionnels.
- Soumission de demande et génération d'échéancier validés.
- Décaissement simulé et enregistrement des paiements.
- Dashboard admin présente les KPI principaux.

## 14. Annexes techniques (suggestions rapides)
- API endpoints clés: `/api/auth/otp/`, `/api/entreprises/`, `/api/demandes/`, `/api/credits/`, `/api/paiements/`, `/api/score/`.
- Modèle de scoring initial: pondération linéaire entre ancienneté (20%), CA estimé (30%), historique remboursement (30%), validation agent (20%).

---
Pour que je prépare une version PDF imprimable ou un document Word, dites-moi et je l'exporte. Voulez-vous que j'ajoute un diagramme de flux et un schéma ERX basique dans le dépôt ?
