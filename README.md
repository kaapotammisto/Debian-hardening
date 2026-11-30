# Debian-hardening
Automates user management and server hardening on a fresh Debian machine with a single Ansible command

# Debian-hardening

Automatisoi Debian-palvelimen käyttäjähallinnan ja perustietoturvan kovennuksen yhdellä idempotentilla Ansible-ajolla.

![Lopputulos](lopputulos.png)

* **Tekijät:** Micke Veistilä & Kaapo ([@kaapotammisto](https://github.com/kaapotammisto))
* **Lisenssi:** GNU General Public License v3.0 (`LICENSE`)

## Lataus ja käyttöönotto

Aja komennot puhtaalla Debian-koneella (vaatii `git`- ja `ansible`-paketit):

```bash
sudo apt update && sudo apt install -y git ansible
git clone [https://github.com/kaapotammisto/Debian-hardening.git](https://github.com/kaapotammisto/Debian-hardening.git)
cd Debian-hardening
ansible-playbook site.yml
```
