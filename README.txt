WB PRIVATE BAR — MISE EN LIGNE RAPIDE

1) Dans Supabase > Authentication > Users, crée ton compte administrateur avec ton e-mail et un mot de passe.
2) Dans Supabase > Authentication > Providers > Email, désactive les nouvelles inscriptions publiques si possible.
3) Révoque immédiatement l'ancienne clé sb_secret_... qui a été partagée. Ne mets jamais une clé secrète dans ces fichiers.
4) Décompresse ce dossier.
5) Va sur https://app.netlify.com/drop depuis un ordinateur, puis glisse le dossier complet wb-private-bar-final.
6) Netlify te donnera une adresse HTTPS. Ouvre-la sur ton téléphone et installe-la sur l'écran d'accueil.
7) Le bouton ⚙️ ouvre l'administration.

Fonctions incluses :
- carte par catégories
- ajout/modification/suppression catégories et boissons
- commandes avec prénom, quantité et note
- commandes en temps réel dans l'administration
- statuts nouvelle / préparation / prête / servie / annulée
- historique invité
- notifications navigateur lorsque l'administration est ouverte
- PWA installable

Limites de cette version :
- les vraies notifications push lorsque l'application est complètement fermée nécessitent un service push côté serveur
- la génération d'images IA nécessite une API serveur sécurisée
- l'ajout de photos se fait par URL pour le moment
