# ORVYN — source SideStore

Source gratuite pour installer et mettre à jour ORVYN dans SideStore.

## Ajouter la source (pour un ami)

1. Installe SideStore et connecte ton Apple ID.
2. Dans SideStore, va dans **Sources**, touche **+**.
3. Colle ce lien :

```text
https://raw.githubusercontent.com/Gabriel56785/orvyn-sidestore/main/apps.json
```

4. Ouvre la source **ORVYN**, touche **Obtenir / Installer**.
5. Si iOS le demande : Réglages → Général → VPN et gestion d'appareil → fais confiance au profil.
6. Refresh dans SideStore avant 7 jours. Les nouvelles versions apparaîtront dans SideStore comme mises à jour.

Lien direct à ouvrir sur l'iPhone :

```text
sidestore://source?url=https://raw.githubusercontent.com/Gabriel56785/orvyn-sidestore/main/apps.json
```

## Publier une nouvelle version (mainteneur)

1. Créer une release GitHub publique `vX.Y.Z` dans `Gabriel56785/orvyn-sidestore`.
2. Joindre l'IPA renommée `ORVYN-X.Y.Z.ipa` comme asset de la release.
3. Mettre à jour `apps.json` : nouvelle entrée en tête de `versions` avec `version`, `buildVersion`, `date`, `downloadURL`, `size` (octets exacts) et notes.
4. Committer `apps.json` sur `main`. SideStore verra la mise à jour au prochain refresh de la source.

## Point critique version

L'IPA 0.8.8 déclare `CFBundleShortVersionString = 1.0` et `CFBundleVersion = 1` dans son Info.plist, malgré `MARKETING_VERSION 0.8.8 / CURRENT_PROJECT_VERSION 56` dans project.yml. L'entrée `apps.json` utilise donc `version: 1.0`, `buildVersion: 1` pour correspondre à l'IPA réelle.

Avant la prochaine release, corriger le build Codemagic/XcodeGen pour que l'Info.plist embarque la vraie version et le vrai numéro de build, sinon SideStore ne détectera pas les mises à jour suivantes (toutes en 1.0/1).
