# EMA Web

Site public/landing page d'EMA, déployé sur Firebase Hosting.

## Structure

- `templates/index.html` : page source
- `static/` : CSS, JavaScript, images et locales sources
- `public/` : bundle généré pour Firebase
- `serve_frontend.py` : serveur de développement Python
- `deploy-frontend.bat` : reconstruction puis déploiement

## Démarrage local

```powershell
.\start-frontend.ps1
```

ou :

```powershell
python serve_frontend.py
```

## Déploiement

```powershell
.\deploy-frontend.bat
```

Le script reconstruit `public/` en copiant le template et les assets sources,
puis exécute Firebase Hosting.

## Règles de maintenance

- modifier `templates/` et `static/`, pas `public/`
- régénérer `public/` avant déploiement
- conserver une dépendance minimale envers le backend
- ne pas copier de secrets dans les assets statiques

## Dépendances avec les autres sous-projets

- `ema-gui` sert l'application EMA principale.
- `ema-dev` fournit les APIs et services backend.
- `ema-admin` est une interface distincte et ne fait pas partie du site public.
