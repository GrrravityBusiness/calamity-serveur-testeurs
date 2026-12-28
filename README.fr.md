# Calamity : serveur de jeu pour les testeurs

*English version: [README.md](README.md).*

Pour tester Calamity, il te faut deux choses :

- **l'app** sur ton téléphone (iPhone ou Android), envoyée sur invitation ;
- **le serveur de jeu** sur un PC Windows, depuis cette page. L'app joue sur ce serveur.

Le téléphone et le PC doivent être sur **le même Wi-Fi**.

Le serveur est fait de programmes déjà compilés : tu n'as rien d'autre à installer sur le PC.

## 1. Installer l'app sur ton téléphone

1. Ouvre l'e-mail d'invitation sur ton téléphone et suis-le. Il installe **App Tester**, l'app qui distribue les versions de test.
2. Dans App Tester, installe **Champions of Calamity**.
   - iPhone : la première fois, App Tester demande d'enregistrer ton appareil. Accepte, puis attends qu'on te dise que la version est prête pour toi.
3. Quand une nouvelle version sort, App Tester te prévient : installe-la depuis App Tester.

## 2. Installer le serveur sur ton PC

1. Ouvre la page de la dernière version : https://github.com/GrrravityBusiness/calamity-serveur-testeurs/releases/latest
2. Télécharge `calamity-serveur-windows.zip`.
3. Clic droit sur le zip, puis « Extraire tout… », dans un dossier de ton choix (par exemple Documents). Ne le lance pas depuis l'intérieur du zip.
4. Dans le dossier `calamity-serveur` extrait, double-clique sur « Calamity Serveur ».
   - La première fois, Windows peut afficher « Windows a protégé votre ordinateur » : clique sur « Informations complémentaires », puis « Exécuter quand même ».
   - Si Windows demande d'autoriser l'accès au réseau : coche « Réseaux privés », puis « Autoriser ».
5. Une page s'ouvre dans ton navigateur. Elle indique que le serveur est « En marche » et l'**adresse** à saisir dans l'app, par exemple `192.168.1.20:8080`.

## 3. Relier l'app au serveur

1. Ouvre Champions of Calamity sur ton téléphone.
2. Ouvre le panneau **Adresse du serveur de jeu** :
   - si l'app affiche « Impossible de charger la carte », touche **Adresse du serveur** ;
   - sinon, sur l'écran de la carte, **appuie longtemps sur le nom de la zone**, en haut.
3. Saisis l'adresse affichée par la page du serveur (par exemple `192.168.1.20:8080`), puis touche **Enregistrer et reconnecter**.

L'app garde l'adresse. Tu ne la ressaisis que si l'adresse du PC change (elle est affichée dans la page du serveur).

## La page du serveur

Garde « Calamity Serveur » ouvert tant que tu joues. La page (`http://127.0.0.1:8089` sur le PC) a trois boutons :

| Bouton | Ce qu'il fait |
|---|---|
| « Relancer » | redémarre le serveur |
| « Arrêter » | arrête le serveur |
| « Mettre à jour » | cherche un serveur plus récent, puis « Installer » le télécharge et relance tout |

- Fermer l'onglet du navigateur n'arrête rien. Pour rouvrir la page, double-clique de nouveau sur « Calamity Serveur ».
- Ta progression n'est gardée que tant que le serveur tourne : si tu l'arrêtes, le relances ou le mets à jour, elle repart de zéro.

## Mettre à jour

Quand une nouvelle version de l'app a besoin d'un serveur plus récent, l'app te le dit : « Ton serveur de jeu est plus ancien que cette version de l'app. »

Sur ton PC, ouvre « Calamity Serveur », clique sur « Mettre à jour », puis sur « Installer ». Tout se fait tout seul : tu n'as rien à télécharger. Si la mise à jour échoue, l'ancienne version est remise en place et continue de tourner.

## Le téléphone ne se connecte pas ?

- Vérifie que le téléphone et le PC sont sur le même Wi-Fi.
- Si ton Wi-Fi est réglé en « Public » sur le PC : Paramètres, Réseau et Internet, Wi-Fi, ton réseau, puis « Réseau privé ».
- S'il y a plusieurs adresses dans la page, essaie celle du Wi-Fi.
- Si la page dit que le port est déjà pris (« Port occupé »), un autre serveur tourne sans doute sur ce PC : ferme-le, puis clique sur « Relancer ».
- Sinon, envoie une photo de la page à la personne qui t'a invité à tester.
