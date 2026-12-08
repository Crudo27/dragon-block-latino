# Dragon Block Latino

Dragon Block Latino is an independent Windows launcher for a Spanish-speaking Minecraft: Java Edition community. It prepares and launches the community's Forge profile. Players sign in with their own Microsoft account and use their own Minecraft: Java Edition entitlement.

**Launcher 0.4.0** · Windows x64 · Java 8 x64 · Minecraft 1.7.10 · Forge 10.13.4.1614

[Microsoft sign-in](#microsoft-sign-in-and-game-services) · [Privacy](#privacy-and-local-data) · [Support](#support) · [Español](#español)

## Using the launcher

1. Install the launcher and open **Importar modpack** to select the community modpack ZIP.
2. In **Opciones**, select Java 8 x64 and enter the server address you want to use.
3. Open **Cuenta** to sign in through Microsoft, then click **Jugar**. The launcher verifies the required game files and downloads missing game files from their official sources.

Direct sign-in requires a Microsoft Entra application that Mojang has approved for Minecraft Services. During testing, the approved application ID can be configured under **Opciones → Aplicación Microsoft**. [Mojang's Java Edition Game Service API review process](https://help.minecraft.net/hc/en-us/articles/16254801392141-New-Java-Edition-Game-Service-API-Review-or-Application-Process)

## Microsoft sign-in and game services

The launcher is a public desktop client for personal Microsoft accounts. It opens Microsoft's sign-in page in the default browser and uses OAuth 2.0 Authorization Code with PKCE (S256) and state validation. It requests `XboxLive.signin` for sign-in and `offline_access` to renew the local session. The registered loopback redirect is `http://localhost/dbl-callback`, with a dynamically assigned local port at runtime.

After Microsoft sign-in, the launcher obtains Xbox Live and XSTS authorization. It calls the following Minecraft Services endpoints to start the game with the player's account.

| Endpoint | Purpose |
| --- | --- |
| `POST /authentication/login_with_xbox` | Exchange Xbox authorization for a Minecraft access token. |
| `GET /entitlements/mcstore` | Verify access to Minecraft: Java Edition. |
| `GET /minecraft/profile` | Read the player's Minecraft name and UUID for the game session. |

## Privacy and local data

- **Sign-in.** Players enter their credentials on Microsoft's site. The launcher sends authentication requests directly to Microsoft, Xbox Live, and Minecraft Services.
- **Session storage.** The launcher holds the Minecraft access token in memory and passes it to the local Java process through standard input. When OS-backed encryption is available on Windows, the launcher saves the Microsoft refresh token, Minecraft profile name, and application client ID in an encrypted file on that device. **Cuenta → Cerrar sesión** clears the launcher's saved session.
- **Settings and diagnostics.** The launcher stores game settings and diagnostic logs locally. Settings include the game folder, Java path, memory allocation, and configured server address. The launcher redacts known session tokens in its diagnostic output. The game and installed mods may create separate logs and crash reports.
- **Multiplayer.** When a player joins a server, the game connects to the configured server and uses Minecraft's multiplayer authentication.

## Support

For launcher problems, use [GitHub Issues](https://github.com/Crudo27/dragon-block-latino/issues). Include the launcher version, Windows version, and the exact error. Review and redact personal information and credentials before sharing diagnostic excerpts.

Dragon Block Latino is an unofficial community project, operated independently of Mojang Studios and Microsoft.

## Español

Dragon Block Latino prepara el modpack de la comunidad y abre Minecraft Java con Forge en Windows. Importa el ZIP, elige Java 8 x64 en **Opciones** y entra a **Cuenta** para iniciar sesión desde el navegador. El launcher comprueba que tu cuenta tenga acceso a Minecraft Java. Usa **Cuenta → Cerrar sesión** para eliminar la sesión guardada en el launcher.

Los apartados de arriba describen los servicios que usa el inicio de sesión, qué datos se guardan en el equipo y dónde pedir ayuda.
