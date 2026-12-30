# ZNotes pour Android

Application Android de ZNotes. Elle embarque le noyau Go compilé avec gomobile et l'interface web de ZNotes.

## Construction

1. Compiler le noyau depuis le dépôt ZNotes : `gomobile bind -tags fts5 -target android -androidapi 24 -o app/libs/kernel.aar znotes/kernel/mobile`.
2. Construire l'interface (`pnpm run build` dans `app/`) puis placer `appearance` et `stage` dans `app/src/main/assets/app.zip`.
3. Dans `local.properties`, définir `znotes.cloudServerUrl` pour la saveur qui se connecte au serveur.
4. Lancer `./gradlew assembleDebug`, ou `./gradlew clean buildReleaseTask` avec un `signings.gradle` copié depuis `signings.templates.gradle`.

## Licence

GNU AGPL-3.0, voir `LICENSE`.
