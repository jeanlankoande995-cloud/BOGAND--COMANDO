BOGANDE COMMANDO — PROJET ANDROID ULTIME 5.1

Ce dossier contient un projet Android Studio basé sur le jeu HTML ULTIME 5.1.
Le jeu, les images et les 8 pistes audio sont intégrés dans app/src/main/assets.
L'application utilise une WebView Android locale, sans connexion Internet pendant le jeu.

CONSTRUIRE L'APK AVEC GITHUB ACTIONS (adapté si tu n'as que ton téléphone)
1. Crée un dépôt GitHub vide nommé Bogande-Commando.
2. Décompresse ce ZIP et envoie TOUS les fichiers du dossier dans le dépôt.
3. Vérifie que le fichier .github/workflows/build-apk.yml est bien présent.
4. Ouvre l'onglet Actions du dépôt.
5. Choisis "Build Android APK", puis "Run workflow".
6. Quand le travail est terminé, ouvre son résultat et télécharge l'Artifact
   BOGANDE-COMMANDO-ULTIME-5-1-APK. Décompresse l'Artifact pour récupérer app-debug.apk.

IMPORTANT
- app-debug.apk est une version de test installable, pas une version Play Store signée.
- Pour Google Play, il faudra générer un Android App Bundle (.aab) signé avec une clé privée
  conservée en sécurité, puis compléter la fiche Play Console et les déclarations requises.
- Ne partage jamais ta clé de signature ni ses mots de passe.
- Le compte développeur et les démarches de publication doivent être gérés par un adulte
  responsable puisque tu as 17 ans.
- Teste l'APK sur plusieurs téléphones avant toute publication.
- Vérifie que tu as les droits nécessaires pour distribuer publiquement toutes les musiques.
