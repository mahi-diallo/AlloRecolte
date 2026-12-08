# AlloRécolte — Prototype (JDL 2026, Thème 3)

Démo interactive : diagnostic IA par photo, réservations (stockage, matériel, transport) et suivi des ouvrages hydrauliques pour la commune de Ndiédieng.

## Lancer
Ouvrir `index.html` dans un navigateur. Aucune installation. Pour un lien public : GitHub → Settings → Pages → branche `main`.

## Contenu
- **Téléphone USSD** : simulateur de `*123#` (menus, réservation, signalement de panne) + lecture vocale type SVI.
- **Diagnostic photo** : envoi d'une photo, résultat avec confiance, traitement et lecture à voix haute.
- **Réservations** : stockage, matériel (détection de conflit de date), transport vers le Louma.
- **Ouvrages (BEL)** : tableau de bord, pannes, journal des alertes.

## Limites (prototype)
- Données fictives, stockées dans le navigateur (localStorage).
- Le diagnostic est simulé ; à remplacer par un modèle de vision réel.
- Voix en français via le navigateur ; wolof/sérère à intégrer avec un moteur TTS dédié.
- USSD/SVI/SMS réels : à raccorder à un opérateur ou agrégateur (ex. Africa's Talking).

Équipe : Groupe Madouka.
