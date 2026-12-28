# Calamity: game server for testers

*Version française : [README.fr.md](README.fr.md).*

To test Calamity you need two things:

- **the app** on your phone (iPhone or Android), sent to you by invitation;
- **the game server** on a Windows PC, from this page. The app plays on this server.

The phone and the PC must be on **the same Wi-Fi network**.

The server is made of ready-to-run programs: there is nothing else to install on the PC. Its window and buttons are in French; the French words are given below.

## 1. Install the app on your phone

1. Open the invitation email on your phone and follow it. It installs **App Tester**, the app that delivers test versions.
2. In App Tester, install **Champions of Calamity**.
   - iPhone: the first time, App Tester asks to register your device. Accept, then wait until you are told the version is ready for you.
3. When a new version comes out, App Tester notifies you: install it from App Tester.

## 2. Install the server on your PC

1. Open the latest release: https://github.com/GrrravityBusiness/calamity-serveur-testeurs/releases/latest
2. Download `calamity-serveur-windows.zip`.
3. Right-click the zip, then **Extract All…** (« Extraire tout… ») into a folder of your choice, for example Documents. Do not run it from inside the zip.
4. In the extracted `calamity-serveur` folder, double-click **Calamity Serveur**.
   - The first time, Windows may show « Windows a protégé votre ordinateur » (Windows protected your PC): click « Informations complémentaires » (More info), then « Exécuter quand même » (Run anyway).
   - If Windows asks to allow network access: tick « Réseaux privés » (Private networks), then « Autoriser » (Allow).
5. A page opens in your browser. It says the server is running (« En marche ») and shows the **address** to type in the app, for example `192.168.1.20:8080`.

## 3. Connect the app to the server

1. Open Champions of Calamity on your phone.
2. Open the **Game server address** panel:
   - if the app shows « Couldn't load the map. », tap **Server address**;
   - otherwise, on the map screen, **press and hold the zone name** at the top.
3. Type the address shown on the server page (for example `192.168.1.20:8080`), then tap **Save and reconnect**.

The app remembers the address. You only need to type it again if the PC's address changes (shown on the server page).

## Using the server page

Keep « Calamity Serveur » running while you play. The page (`http://127.0.0.1:8089` on the PC) has three buttons:

| Button | What it does |
|---|---|
| « Relancer » (Restart) | restarts the server |
| « Arrêter » (Stop) | stops the server |
| « Mettre à jour » (Update) | checks for a newer server, then « Installer » (Install) downloads it and restarts everything |

- Closing the browser tab does not stop the server. To reopen the page, double-click « Calamity Serveur » again.
- Your progress only lasts while the server runs: stopping, restarting or updating it starts from zero.

## Updating

When a new version of the app needs a newer server, the app tells you: « Your game server is older than this version of the app. »

On your PC, open « Calamity Serveur », click « Mettre à jour » (Update), then « Installer » (Install). Everything is automatic: there is nothing to download yourself. If the update fails, the previous version is put back and keeps running.

## The phone does not connect?

- Check that the phone and the PC are on the same Wi-Fi network.
- If your Wi-Fi is set to « Public » on the PC: Settings, Network & Internet, Wi-Fi, your network, then « Réseau privé » (Private network).
- If the page shows several addresses, try the Wi-Fi one.
- If the page says the port is already taken (« Port occupé »), another server is probably running on this PC: close it, then click « Relancer » (Restart).
- Otherwise, send a photo of the server page to the person who invited you to test.
