# Politique de confidentialité

Dernière mise à jour : 30 décembre 2026

Cette politique explique quelles données l’application Qurb traite, pourquoi, et comment vous pouvez les contrôler. Je développe et maintiens l’application seul, donc « je » dans ce texte désigne le développeur.

## Sans compte

L’application fonctionne sans inscription. Les signets, la progression de lecture, les favoris, la ville choisie, les réglages et les fichiers téléchargés sont conservés uniquement sur votre téléphone. Je ne les reçois pas.

## Connexion avec Google

Si vous vous connectez avec Google, je reçois votre nom, votre adresse e-mail, votre photo de profil et l’identifiant de votre compte via [Firebase Authentication](https://firebase.google.com/support/privacy) (Google). Je les utilise pour afficher votre profil et synchroniser vos données entre vos appareils.

## Synchronisation

Si vous vous connectez, vos signets, douas et adhkar favoris, récitateurs et sourates favoris, votre progression et vos réglages, y compris la ville choisie dans la liste, sont conservés dans Firebase, le service cloud de Google. La position du téléphone, le son du microphone et vos propres fichiers d’adhan n’y sont pas envoyés. À la déconnexion, signets et progression sont enregistrés dans le cloud puis supprimés du téléphone.

## Localisation

L’autorisation sert uniquement à trouver votre ville pour les heures de prière et la direction de la Kaaba. L’application demande une position approximative, et seulement lorsqu’elle est ouverte. Le calcul se fait sur le téléphone, je ne reçois pas votre position. Le nom de la ville est fourni par le service de géocodage du téléphone, en général celui de Google. Vous pouvez refuser et choisir une ville dans la liste.

## Microphone et mode Par cœur

En mode Réciter, l’application vous écoute réciter une sourate de mémoire et la compare au texte. Cela nécessite le micro : l’application demande l’autorisation la première fois que vous activez le mode, et le micro ne fonctionne que pendant la vérification. Votre voix n’est pas enregistrée et ne m’est pas envoyée.

- Si vous avez téléchargé le modèle de reconnaissance (bouton du mode Réciter, environ 60 Mo), la récitation est reconnue directement sur votre téléphone, sans Internet. Le modèle est whisper-base-ar-quran de Tarteel AI (licence Apache-2.0) ; il est téléchargé depuis [Hugging Face](https://huggingface.co/privacy).
- Tant que le modèle n’est pas téléchargé, la reconnaissance vocale intégrée du téléphone est utilisée (Google sur Android, Apple sur iPhone). Elle peut envoyer l’audio aux serveurs de son entreprise selon les règles de celle-ci : [Google](https://policies.google.com/privacy), [Apple](https://www.apple.com/legal/privacy/).

## Notifications

L’adhan, l’iqama et les rappels sont créés sur le téléphone lui-même. L’autorisation des alarmes exactes est nécessaire pour qu’ils arrivent à l’heure.

## Textes et audio téléchargés

- Les textes de l’interface, le Coran en arabe et ses traductions, les douas, les adhkar, les 99 noms, les nouvelles, les voix d’adhan et ce document sont téléchargés depuis [GitHub](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement) et [jsDelivr](https://www.jsdelivr.com/terms/privacy-policy-jsdelivr-net).
- L’audio des versets est chargé depuis [everyayah.com](https://everyayah.com) ; l’audio des sourates et la liste des récitateurs proviennent de [mp3quran.net](https://mp3quran.net).
- Le modèle de reconnaissance du mode Réciter provient de [Hugging Face](https://huggingface.co/privacy), uniquement si vous le téléchargez.

Ces services voient votre adresse IP, comme tout site web que vous ouvrez. Je ne partage avec eux aucune autre information vous concernant.

## Ce que je ne fais pas

- Je n’affiche pas de publicité et n’utilise pas d’identifiants publicitaires.
- Je ne vends pas vos données et ne les partage pas à des fins marketing.

## Conservation et suppression

Les données du cloud sont conservées tant que vous avez un compte. Vous pouvez supprimer le compte et ces données dans votre profil. Les données du téléphone disparaissent avec l’application. Vous pouvez retirer les autorisations dans les réglages du téléphone.

## Modifications

Si cette politique change, la nouvelle version apparaîtra dans l’application et la date en haut sera mise à jour.

## Contact

Questions sur vos données : [yi.mutawir@gmail.com](mailto:yi.mutawir@gmail.com)

Voir aussi les [Conditions d’utilisation](terms).
