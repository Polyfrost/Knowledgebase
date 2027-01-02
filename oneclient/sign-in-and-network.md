---
description: Microsoft sign-in, Discord linking, connection and download errors in OneClient.
---

# Sign-in and network problems

## Accounts

OneClient needs a Microsoft account that owns Minecraft Java. Cracked or offline accounts are not supported.

### Sign in from your phone

Start sign-in in the launcher to get a code. Open microsoft.com/link on your phone, enter the code and sign in.

### Microsoft login fails with a 404

Errors: a 404 during login, or `MinecraftProfile ... 404`.

* The Microsoft account does not own Minecraft (wrong account, or a family member's account). Sign in with the account that owns it.
* If it is the right account, the problem is on Microsoft's side (for example after changing the account email). It fails on other launchers too. Sign in through the official Minecraft Launcher first, or contact Microsoft.

### Microsoft sign-in shows "Bad Request"

The page is `account.live.com/Consent/Update`. This is a problem on Microsoft's side and it hits other launchers too. Try again in a few hours.

### Child account cannot sign in

Xbox error `2148916238`. Child accounts cannot sign in to OneClient at the moment.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

### Servers reject you after you changed your Minecraft username

The launcher can keep your old name for up to a day after the change.

Known bug. Fixed in the next OneClient launcher update. Restart the launcher once it is out.

### OneClient shows a different name than my Xbox name

OneClient shows your Minecraft Java name. The Xbox gamertag is separate, so changing it does not change your Java name. Change the Java name on minecraft.net.

### Discord linking says "you must verify your account"

This is Discord's own check, not OneClient. Verify your Discord account (email or phone), then try the link again, or in another browser.

## Social features or the marketplace do not load

Socials or the marketplace do not load while normal internet works.

Your ISP blocks or cannot reach Cloudflare. Polyfrost online services are behind Cloudflare.

### Workaround

Use a VPN (for example ProtonVPN). Cloudflare WARP helps for some users, but not when the ISP blocks Cloudflare itself. A VPN adds ping, so use split tunneling for the launcher only, or turn it off for PvP.

## Game files fail to download

Errors such as:

* `No such host is known (os error 11001)`
* connect timeouts or "forcibly closed" for `resources.download.minecraft.net` or `piston-data.mojang.com`
* a "Polyfrost services are experiencing issues" banner (shown when the launcher cannot reach the Polyfrost status page)

The network or DNS drops the connections. A VPN is a common cause.

### Solution

1. Turn off the VPN, or restart the PC and router.
2. Launch again.

## Downloads freeze after a few KB on every try

Small files download, but libraries and images fail each time, also after a restart. Some networks cut every connection after about 16 KB.

Known bug, being fixed. Open a support ticket with your latest.log so we can track it.

## Mods do not download, `UnknownIssuer` in the launcher log (Windows)

Every download from `cdn.modrinth.com` fails with `UnknownIssuer`, and the game starts without the OneClient mods. Windows is missing the root certificate Modrinth uses, often because automatic root certificate updates are off or blocked.

Sometimes only some downloads fail. The game can then close at launch because a mod such as Fabric API or OneConfig is missing. The launcher should not start the game in that state. That is also being fixed.

### Solution

Known bug. Fixed in the next OneClient launcher update. Restart the launcher once it is out. Until then, open `https://cdn.modrinth.com` once in Microsoft Edge so Windows can fetch the certificate, install pending Windows updates, then restart the launcher. If it still fails, open a support ticket with your launcher log.

## Black screen on first launch, `PKIX path building failed` in the log

The router, ISP filter or antivirus intercepts secure connections, so downloads fail and game files are missing.

### Solution

1. Connect through another network, for example a phone hotspot.
2. Run **Verify Files** on the instance.
3. Launch again.

## Can't join an Aternos server, `cookie_request` error

The game or a Hotwire report shows a `DecoderException` for `clientbound/minecraft:cookie_request`. This is a kick from Aternos that the game can't read, not a crash. Aternos sends it when the server is still starting or when the address has no port.

Wait until the server is online, then copy the full address with the port from Aternos. The port can change, so copy it again if joining stops working.
