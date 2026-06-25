# LITO FINANCE - Plateforme de Financement Digital

## Présentation

LITO FINANCE est une plateforme digitale permettant aux entrepreneurs et MPME d'accéder à des financements rapides pour soutenir leur fonds de roulement, développée pour PK GLOBAL PARTNERS.

## Fonctionnalités Implémentées

### 1. Gestion des Utilisateurs
- Modèle User personnalisé avec rôles (Entrepreneur, Agent terrain, Analyste crédit, Administrateur)
- Inscription et authentification
- Gestion des profils

### 2. Profil Entrepreneurial
- Création de profil entreprise avec :
  - Nom, secteur d'activité
  - Ancienneté, chiffre d'affaires estimé
  - Nombre d'employés
  - Photo du commerce
  - Localisation GPS

### 3. Produits Financiers
- **LITO START**: 100-500 USD, 30 jours, 7% intérêt
- **LITO BIZ**: 500-1000 USD, 60 jours, 6% intérêt
- **LITO GROW**: 1000-5000 USD, 90-180 jours, 5% intérêt

### 4. Système de Scoring de Crédit Automatisé
Le scoring analyse :
- Ancienneté de l'activité (max 25 points)
- Historique des crédits (max 25 points)
- Volume d'activité (max 20 points)
- Validation par agent terrain (max 15 points)
- Historique de remboursement (max 15 points)
- Score total sur 100

### 5. Demande de Financement
- Choix du produit financier
- Sélection du montant
- Validation des informations
- Soumission automatique avec calcul du score

### 6. Gestion des Crédits
- Génération automatique du contrat
- Calcul automatique des intérêts et frais
- Génération de l'échéancier de remboursement
- Suivi des statuts (actif, clos, en défaut)

### 7. Dashboard Entrepreneur
- Affichage des crédits en cours
- Montant restant
- Historique des paiements
- Score de crédit

### 8. Dashboard Administrateur
- Gestion des utilisateurs
- Validation des crédits
- Suivi des remboursements
- Statistiques en temps réel

### 9. Reporting et Statistiques
- Nombre d'entrepreneurs financés
- Volume total de crédits
- Taux de remboursement
- Taux de défaut
- Répartition par produit financier
- Répartition par secteur d'activité
- Évolution mensuelle

### 10. Intégration Mobile Money (Préparée)
Services prêts pour :
- Orange Money
- Airtel Money
- M-Pesa

## Installation

### Prérequis
- Python 3.8+
- Django 6.0.6
- Virtual environment

### Étapes d'installation

1. **Cloner le projet**
```bash
cd c:\Users\Ir FABRICE\Desktop\projet_django
```

2. **Activer l'environnement virtuel**
```bash
venv\Scripts\activate
```

3. **Installer les dépendances**
```bash
pip install django pillow
```

4. **Exécuter les migrations**
```bash
python manage.py makemigrations
python manage.py migrate
```

5. **Initialiser les produits financiers**
```bash
python manage.py init_produits
```

6. **Initialiser les données de démonstration (optionnel)**
```bash
python manage.py init_demo_data
```

7. **Lancer le serveur**
```bash
python manage.py runserver
```

## Comptes de Test

Après avoir exécuté `init_demo_data`, vous pouvez utiliser les comptes suivants :

- **Admin**: `admin` / `admin123`
- **Entrepreneur**: `entrepreneur` / `demo123`
- **Agent**: `agent` / `demo123`
- **Analyste**: `analyste` / `demo123`

## Configuration

### Configuration Mobile Money (Optionnel)

Ajoutez dans `mon_site/settings.py` :

```python
# Orange Money
ORANGE_API_KEY = 'your_api_key'
ORANGE_API_SECRET = 'your_api_secret'
ORANGE_API_URL = 'https://api.orange.com'

# Airtel Money
AIRTEL_API_KEY = 'your_api_key'
AIRTEL_API_SECRET = 'your_api_secret'
AIRTEL_API_URL = 'https://payment-api.airtel.com'

# M-Pesa
MPESA_API_KEY = 'your_api_key'
MPESA_API_SECRET = 'your_api_secret'
MPESA_API_URL = 'https://api.safaricom.co.ke'
```

### Configuration OTP par SMS (À implémenter)

Pour l'authentification OTP par SMS, vous aurez besoin d'un fournisseur de services SMS comme :
- Twilio
- Africa's Talking
- Orange SMS API

## Structure du Projet

```
projet_django/
├── lito_finance/
│   ├── models.py          # Modèles de données
│   ├── views.py           # Vues et logique métier
│   ├── forms.py           # Formulaires
│   ├── urls.py            # URLs de l'application
│   ├── users.py           # Modèle User personnalisé
│   ├── services.py        # Services Mobile Money
│   ├── admin.py           # Configuration admin
│   ├── templates/         # Templates HTML
│   ├── static/            # Fichiers statiques (CSS)
│   └── management/        # Commandes de gestion
├── mon_site/
│   ├── settings.py        # Configuration Django
│   ├── urls.py            # URLs principales
│   └── wsgi.py            # Configuration WSGI
├── manage.py              # Script de gestion Django
└── db.sqlite3             # Base de données SQLite
```

## URLs Principales

- **Accueil**: `/`
- **Inscription**: `/register/`
- **Dashboard Entrepreneur**: `/dashboard/`
- **Demande de crédit**: `/demande-credit/`
- **Détails crédit**: `/credit/<id>/`
- **Dashboard Admin**: `/admin/dashboard/`
- **Gestion demandes**: `/admin/demandes/`
- **Gestion utilisateurs**: `/admin/users/`
- **Gestion crédits**: `/admin/credits/`
- **Rapports**: `/admin/reports/`
- **Admin Django**: `/admin/`

## Sécurité

- Authentification par mot de passe
- Gestion des rôles et permissions
- Protection CSRF
- Validation des formulaires
- Chiffrement des mots de passe

## Prochaines Étapes

1. **Implémenter l'authentification OTP par SMS**
2. **Configurer les API Mobile Money réelles**
3. **Ajouter des tests unitaires**
4. **Déployer en production**
5. **Créer l'application mobile (Flutter/React Native)**

## Support

Pour toute question ou problème, contactez l'équipe de développement.

---

**Développé pour PK GLOBAL PARTNERS**
