# Victory Shield for Linux (unofficial port)

> **Not affiliated with, endorsed by, or supported by Victory Shield or Covenant Eyes.**
> This is an independent, community-built Linux client. "Victory Shield" and "Covenant Eyes" are trademarks of their respective owners and are used here only to describe what this software works with.

## Executive summary

Victory Shield and Covenant Eyes offer accountability and filtering apps for several platforms, but not for Linux. This project fills that gap: it is a **Linux port** that lets someone who already has a Victory Shield / Covenant Eyes account bring their Linux computers under the same accountability as their other devices, reporting to the same dashboard and accountability partners.

- **Independent.** This is not an official product. It contains **no Victory Shield or Covenant Eyes code**; every program in these packages was written independently for Linux.
- **No vendor models are shipped.** The models the service uses are downloaded from the Victory Shield / Covenant Eyes server, for the signed-in account, after sign-in.
- **What you need.** A Victory Shield or Covenant Eyes account of your own. Your use of their service stays under their terms.
- **What is published here.** Installable packages only, on the [Releases](../../releases) page. The source code is not published.

## Supported distributions

| Distribution | Package |
|---|---|
| Debian 12 / 13 (and Kali) | `.debian12` / `.debian13` `.deb` |
| Ubuntu 22.04 / 24.04 | `.ubuntu2204` / `.ubuntu2404` `.deb` |
| RHEL / Rocky / Alma 9 | `.el9.x86_64.rpm` (needs EPEL and CRB) |
| Fedora 42 | `.fedora42.x86_64.rpm` |
| openSUSE Tumbleweed / Leap 15.6 | `.opensusetumbleweed` / `.opensuseleap156` `.rpm` |
| Arch Linux | `-x86_64-arch.pkg.tar.zst` |

All packages are for 64-bit x86 (x86_64 / amd64).

## Install

Download the package for your distribution from the latest release and install it with your package manager, for example:

```sh
sudo apt install ./victory-shield_<version>-1.debian13_amd64.deb      # Debian, Ubuntu, Kali
sudo dnf install ./victory-shield-<version>-1.fedora42.x86_64.rpm     # Fedora, RHEL 9
sudo zypper install ./victory-shield-<version>-1.opensusetumbleweed.x86_64.rpm   # openSUSE
sudo pacman -U ./victory-shield-<version>-1-x86_64-arch.pkg.tar.zst   # Arch
```

Then sign in from the desktop with **Victory Shield account** using your Victory Shield / Covenant Eyes account.

## Sign in from the command line

You can also sign in from a terminal, for example over SSH or on a computer without a desktop sign-in prompt. Run these as the user being monitored, not with `sudo`:

```sh
vslogin login --username YOUR_USERNAME    # asks for your password
vslogin register                          # registers this computer to your account
vslogin verify                            # optional: checks the sign-in
```

Use the same username (or email address) and password as on your other devices. The password is typed at the prompt and is never shown or saved. Monitoring starts for that user once `register` finishes; no restart is needed.

Other commands:

- `vslogin show` shows which account this computer is signed in to.
- `vslogin --help` lists every command.

## Disclaimer

THIS SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR CONTRIBUTORS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

In addition:

- **No affiliation.** This project is not made, reviewed, endorsed or supported by Victory Shield or Covenant Eyes. Do not contact their support about this client.
- **No guarantee.** This software may miss activity, fail, or stop working at any time, including when the vendor changes its service. Do not rely on it as your only safeguard.
- **Your account, their terms.** You need your own Victory Shield or Covenant Eyes account. Using it with this client is your responsibility and remains subject to the vendor's terms of service and privacy policy.
- **Privacy and consent.** Like the official apps, this client sends activity from the computer to the vendor's service and the account's accountability partners. Install it only on computers you own or administer, and only for people who have agreed to accountability monitoring.
- **System changes.** The packages install system-wide services and settings. Test on a computer you can recover, and keep backups.
- **Trademarks.** All product names, logos and brands are the property of their respective owners. Their use here is for identification only and does not imply endorsement.
