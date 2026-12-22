# Mettre le site du dépôt en ligne (GitHub Pages + Firebase)

## A. Firebase (la base de données) — 10 min
1. Va sur https://console.firebase.google.com → « Créer un projet » (nom : depot-enr). Désactive Google Analytics.
2. Menu « Authentication » → Commencer → « E-mail/Mot de passe » → Activer.
   Onglet « Utilisateurs » → « Ajouter un utilisateur » : crée TON compte (admin) et le compte du gars du dépôt.
3. Menu « Firestore Database » → Créer une base → mode production → région europe-west.
   Onglet « Règles » : colle le contenu de firestore.rules (avec TON e-mail admin) → Publier.
4. Roue ⚙ « Paramètres du projet » → « Tes applications » → icône </> (Web) → nom « depot » → Enregistrer.
   Copie le bloc firebaseConfig et colle les valeurs dans config.js. Mets aussi ton e-mail dans adminEmail.

## B. GitHub (le site) — 5 min
1. Sur https://github.com → « New repository » → nom : depot-enr → Public → Create.
2. « Add file » → « Upload files » → glisse index.html et config.js → Commit.
3. « Settings » → « Pages » → Source : « Deploy from a branch », branche main, dossier / (root) → Save.
4. Attends 1-2 min : ton lien est https://TON-PSEUDO.github.io/depot-enr/

## C. Dernière étape Firebase
Authentication → Paramètres → « Domaines autorisés » → Ajouter : TON-PSEUDO.github.io

## Utilisation
- Toi : connecte-toi avec ton compte admin → tableau de bord complet. Le catalogue des 139 modèles se charge tout seul à ta 1re connexion.
- Le gars du dépôt : il ouvre le lien dans Chrome Android, se connecte avec son compte → seulement « Saisir un code » et « Au dépôt ».
  Astuce : menu Chrome ⋮ → « Ajouter à l'écran d'accueil » pour l'avoir comme une appli.
- Il ne peut PAS créer de codes : c'est bloqué par les règles Firebase, pas seulement caché.
