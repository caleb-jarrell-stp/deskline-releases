# Deskline

A home screen and phone app for the **Grandstream GXV3370** desk phone. It doesn't work on other phones.

## Two editions
- **`Deskline-….apk`**: the phone, its home screen and desk tools. Take this one if you're not sure.
- **`Deskline-…-personal.apk`**: the same, plus a laptop's music and Claude Code sessions, and Uniview cameras. The laptop part needs a small helper there (see below), the cameras a recorder of your own.

Each edition updates itself to its own newer versions. Installing one over the other keeps your settings.

## Install
On the desk phone:
1. Open this page in the phone's browser, go to **Releases**, and tap the newest file of the edition you want (see below).
2. Open the downloaded file and tap **Install**. If the phone says it blocks unknown sources, tap **Settings**, switch **Unknown sources** on, and open the file again.
3. Tap **Open**. Setup shows you the rest, starting with making Deskline the home screen.

Your phone's account, contacts and call log stay as they are. Later versions show up on the phone by themselves, and it asks before it installs one.

## Connect your laptop (personal edition, Linux only)
The helper shows your music, your Claude Code sessions and your token use on the phone, and pauses music during calls. The laptop and the phone have to be on the same network.

1. On the laptop, download `deskline-helper-linux.sh` from the newest release.
2. In a terminal, in the folder it's in: `bash deskline-helper-linux.sh`. It asks before every change, and Enter means no. Say yes to installing the helper, and to opening TCP port 47600 if it asks about the firewall. The rest is optional. To only look first, add `--check`.
3. It shows a pairing code. On the phone, open **Deskline settings > Laptop** and type it in.
4. `~/.local/bin/deskline-helper status` on the laptop tells you whether the phone is connected.

If the phone can't find the laptop, type the laptop's address there too. Several people on one network can each use their own: a phone only connects to the laptop whose code it has.

Music needs a player that shows up in the desktop's own media controls, such as Spotify. The phone gets song titles, folder names and numbers, never your prompts or code. They aren't encrypted on the way, so use it on networks you trust.

To update the helper, run the newest file the same way. To remove it: `~/.local/bin/deskline-helper uninstall`.

## Remove Deskline
On the phone: Android's Settings > Apps > Deskline > Uninstall. Grandstream's own screens come back.
