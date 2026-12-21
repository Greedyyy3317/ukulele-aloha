# Ukulélé Aloha : projet pour fabriquer l'APK

Ce dossier contient l'application (dans `www/index.html`) et tout ce qu'il faut pour la transformer en APK Android avec Capacitor.

## Méthode A : sans rien installer (GitHub)
1. Créez un compte gratuit sur github.com, puis un nouveau dépôt (« New repository »).
2. Dans le dépôt : « Add file » > « Upload files », glissez tout le contenu de ce dossier (y compris le dossier `.github`), puis « Commit changes ».
3. Ouvrez l'onglet « Actions », choisissez « Build APK », puis « Run workflow ».
4. Au bout de 5 à 10 minutes, ouvrez l'exécution terminée et téléchargez « ukulele-apk » (un fichier zip contenant `app-debug.apk`).
5. Copiez `app-debug.apk` sur le téléphone et ouvrez-le. Android demandera d'autoriser l'installation depuis cette source.

## Méthode B : sur ordinateur avec Android Studio
1. Installez Node.js 18 ou plus récent et Android Studio.
2. Dans ce dossier : `npm install`, puis `npx cap add android`. Ajoutez dans `android/app/src/main/AndroidManifest.xml`, juste avant `<application`, les lignes `<uses-permission android:name="android.permission.RECORD_AUDIO" />` et `<uses-permission android:name="android.permission.MODIFY_AUDIO_SETTINGS" />`. Puis `npx capacitor-assets generate --android` et `npx cap sync android`.
3. `npx cap open android`, puis dans Android Studio : Build > Build Bundle(s) / APK(s) > Build APK(s).

## Notes
- L'icône (un ukulélé sur fond de lagon) et l'écran de démarrage (votre photo) sont créés automatiquement à partir du dossier `assets`.
- L'accordeur utilise le micro : Android demande l'autorisation au premier usage, acceptez-la.
- Cet APK « debug » convient pour votre téléphone. Pour le Play Store il faut un bundle signé (AAB) et un compte développeur.
- Après chaque modification de `www/index.html`, relancez la construction.
- La police du titre (Pacifico) demande internet ; sans connexion une police de remplacement est utilisée.
