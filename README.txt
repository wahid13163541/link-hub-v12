Link hub - v12  (Android, Kotlin, Media3)

Build:
1. Ouvrir ce dossier dans Android Studio (Koala ou plus recent), attendre la synchronisation Gradle.
2. Build > Build Bundle(s) / APK(s) > Build APK(s).
3. L'APK se trouve dans app/build/outputs/apk/debug/.

Personnalisation (MainActivity.kt):
- HOSTS_URL     : lien GitHub dont le contenu (une ligne) est l'hote, lu a chaque lancement.
- PLAYLIST_NAME : nom de playlist fixe "v12".
- Couleurs      : WHITE / ORANGE / PURPLE.

Utilisation: l'utilisateur saisit seulement Username et Password (Xtream Codes).
Le nom de playlist et l'hote sont affiches en lecture seule.
