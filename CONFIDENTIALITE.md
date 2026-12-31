# Règles de confidentialité de Lucarne

*Mises à jour le 31 décembre 2026*

Lucarne est un lecteur. Elle ne demande ni compte Lucarne, ni publicité, ni mesure d'audience, et ne vend aucune donnée.

## Ce qui reste sur votre appareil

Vos listes de chaînes avec leurs identifiants, vos favoris, votre historique, vos profils et vos réglages sont gardés sur votre appareil. L'auteur de Lucarne ne les reçoit pas. Une seule exception : une liste que vous faites saisir à distance passe par son serveur, chiffrée, sans qu'il puisse la lire (voir plus bas).

## Avec qui votre appareil échange

Comme pour tout échange sur Internet, chacun de ces services voit l'adresse IP de votre appareil.

- **Le fournisseur de votre liste.** Lucarne se connecte aux adresses que vous avez saisies, avec vos identifiants, pour lire les chaînes, les films, les images et le guide.
- **TMDB**, pour les affiches et les résumés, si une clé est enregistrée. Il reçoit le titre recherché.
- **OpenSubtitles**, pour les sous-titres, si vous l'avez réglé. Il reçoit le titre recherché et la langue, et votre compte OpenSubtitles.
- **Trakt**, dans les versions avant la 1.6.24 seulement, si vous avez relié votre compte. Il reçoit les films et les épisodes vus jusqu'au bout, jamais ceux qui sont verrouillés, masqués ou pour adultes.
- **YouTube**, seulement si vous ouvrez une bande-annonce.
- **Google Play**, pour l'achat de Premium. Google traite le paiement ; Lucarne sait seulement si Premium est acheté.
- **Google Drive**, si vous le reliez. Voir plus bas.
- **Le serveur de Lucarne** (lucarne.brianplus.com), si vous choisissez « Faire ajouter à distance » ou si vous acceptez l'envoi des rapports de bugs. Voir plus bas.

La recherche à la voix est celle d'Android : Lucarne n'utilise pas le micro et reçoit seulement les mots reconnus.

## Faire ajouter une liste à distance

Vous pouvez donner un code à une personne de votre choix, par exemple votre fournisseur, pour qu'elle saisisse votre liste depuis chez elle. Rien n'est échangé si vous n'utilisez pas ce bouton.

- **Ce qui passe par le serveur de Lucarne.** L'adresse de la liste, ses identifiants et la réponse de votre appareil, chiffrés entre la page de cette personne et votre appareil. Le serveur ne reçoit pas le code qui permet de les lire.
- **Combien de temps.** Le serveur garde la liste chiffrée en mémoire, sans l'écrire sur son disque, jusqu'à la réponse de votre appareil et 24 heures au plus. La réponse chiffrée est effacée au bout de 24 heures au plus. Il garde aussi en mémoire l'adresse IP des appareils qui s'y connectent, pour empêcher les abus.
- **Votre accord.** Aucune liste n'est ajoutée sans votre accord sur votre appareil.
- **La personne à qui vous donnez le code** connaît la liste qu'elle saisit et apprend si elle a été ajoutée, refusée ou si elle ne fonctionne pas. Ne donnez le code qu'à quelqu'un en qui vous avez confiance.

## Rapports de bugs

Quand Lucarne se trompe, elle le note et vous demande une fois si elle peut l'envoyer. Rien ne part sans votre accord, sauf ce que vous écrivez vous-même dans « Signaler un problème ». Un rapport contient l'erreur, les dernières lignes du journal, la version de Lucarne et le modèle de l'appareil. Les noms, adresses et mots de passe de vos listes en sont retirés. L'auteur de Lucarne s'en sert seulement pour corriger l'application. Le choix se change dans Réglages > Sauvegarde.

## Google Drive

**Google Drive est facultatif.** Lucarne n'y accède que si vous le reliez vous-même dans Réglages > Sauvegarde.

- **Ce que Lucarne voit.** Seulement les fichiers qu'elle a créés dans votre Drive. Elle ne peut ni lire ni modifier vos autres fichiers.
- **Ce que Lucarne y range.** Un seul fichier, dans un dossier « Lucarne », qui contient :
  - Vos listes de chaînes, avec leur adresse, leur nom d'utilisateur et leur mot de passe, et les adresses de vos guides des programmes.
  - Vos favoris, vos listes personnelles, votre liste « À voir », vos notes, vos rappels et les titres écartés.
  - Votre historique daté, l'endroit où vous vous êtes arrêté et les repères de génériques.
  - Vos profils, les groupes masqués ou verrouillés et vos réglages. Le code parental y est sous forme d'empreinte, pas en clair.
  - Les clés et comptes de services que vous avez saisis, comme TMDB et OpenSubtitles, mot de passe compris.
- **Ce qui reste sur l'appareil.** Vos enregistrements, vos téléchargements, les listes lues dans un fichier, la liaison avec Trakt et certains réglages propres à l'appareil, comme ceux de l'image et du son.
- **Protection.** Ce fichier est chiffré sur votre appareil avec une phrase secrète que vous choisissez. Sans elle, il est illisible.
- **Partage.** La sauvegarde va directement de votre appareil à votre Google Drive. L'auteur de Lucarne ne la reçoit pas. Les données venant de Google Drive ne sont ni vendues, ni transmises, ni utilisées pour de la publicité.
- **Arrêter.** « Désactiver » dans Lucarne oublie la liaison sur cet appareil. Pour retirer l'accès partout, allez sur https://myaccount.google.com/connections. Pour effacer la sauvegarde, supprimez le dossier « Lucarne » de votre Drive.

L'utilisation des informations reçues des API Google respecte les [règles relatives aux données utilisateur des services d'API Google](https://developers.google.com/terms/api-services-user-data-policy), y compris les exigences d'utilisation limitée.

## Effacer vos données

Désinstaller Lucarne efface ce qu'elle garde sur l'appareil. Pour faire effacer un rapport de bug, écrivez à l'adresse de contact.

Contact : cybermorph@outlook.fr
