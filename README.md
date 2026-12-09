# Composition – Application Android (APK)

Ce projet encapsule votre fichier HTML « RESULTAS_COMP-2_0_9.html »
dans une application Android native (WebView) : mêmes fonctions,
sauvegarde automatique (localStorage) incluse, Tesseract.js (OCR)
et pdf.js fonctionnent via Internet.

## Contenu
- `app/src/main/assets/index.html`  -> votre application web
- `app/src/main/java/.../MainActivity.java` -> WebView (JS + localStorage actives)
- Icônes de lancement générées (bordeaux, style « fiche de notes »)

## Option A — Android Studio (le plus simple)
1. Installez **Android Studio** : https://developer.android.com/studio
2. Menu **File → Open** et choisissez ce dossier (`CompositionApp`).
3. Attendez la fin de la synchronisation Gradle (1re fois : télécharge
   le SDK, patience selon la connexion).
4. Menu **Build → Build App Bundle(s)/APK(s) → Build APK(s)**.
5. Bouton **locate** : `app/build/outputs/apk/debug/app-debug.apk`
   -> copiez ce fichier sur le téléphone et installez-le
   (autoriser « sources inconnues » à la demande).
   APK release signé : Build → Generate Signed App Bundle/APK.

## Option B — GitHub (APK sans rien installer sur le PC)
1. Créez un dépôt sur https://github.com et envoyez-y ce dossier.
2. Onglet **Actions** → le workflow « Build APK » se lance tout seul.
3. À la fin, téléchargez l'artefact `composition-apk` (contient le .apk).

## Option C — Ligne de commande (SDK déjà installé)
    ./gradlew assembleDebug      (Windows : gradlew.bat assembleDebug)
Le « gradle wrapper » est déjà inclus (gradlew, gradlew.bat, dossier gradle/).
APK : `app/build/outputs/apk/debug/app-debug.apk`

## Notes
- Tout fonctionne hors ligne (notes, calculs, sauvegarde locale).
  Seuls l'OCR, la lecture PDF et les CDN exigent Internet.
- Les données restent sur l'appareil même en fermant l'application.
- Mise à jour : remplacez `app/src/main/assets/index.html` puis recompilez.

---
Créé par THIEI MONDJUI ULRICH · 0779359287 · einsteinalvine24@gmail.com
