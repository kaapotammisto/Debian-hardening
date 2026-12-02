# Debian-hardening

Automatisoi Debian-palvelimen käyttäjähallinnan ja perustietoturvan kovennuksen yhdellä idempotentilla Ansible-ajolla.

Lopputulos
 - Ensimmäisellä ajolla Ansible loi käyttäjät oskari (sudo oikeuksilla), pekan ja lauran tilat olivat jo absentissa joten heille ei tarvinnut tehdä mitään. Kovennusroolissa paketit, root kirjautumisen esto, ja automaattiset päivitykset muuttuivat, handler latasi SSH:n asetukset uudelleen.
<img width="1002" height="527" alt="Screenshot 2026-11-30 at 20 04 13" src="https://github.com/user-attachments/assets/f5395b8f-a479-4c8f-b5f6-94c14ecfa66f" />

- Toisella ajolla mikään ei muuttunut koska kone oli jo halutussa tilassa mikä osoittaa idempotenssin. Varoitus valmiista SSH-avaimista voi jättää huomioimatta, sillä moduuli ei ylikirjoita jo tehtyä avainta, ja handleria ei ajettu koska mikään ei muuttunut.
<img width="1002" height="527" alt="Screenshot 2026-11-30 at 20 04 30" src="https://github.com/user-attachments/assets/84500206-148b-4bc1-9260-e050f2d70dfd" />

Ajot tehtiin palautetulla snapshotilla. Ennen koko projektin alkua otin snapshotin, ja kokeilin gitin kloonauksen avulla toimiiko ohjelmat.



* **Tekijät:** Micke Veistilä & Kaapo Tammisto ([@kaapotammisto](https://github.com/kaapotammisto))
* **Lisenssi:** GNU General Public License v3.0 (`LICENSE`)

## Lataus ja käyttöönotto

Aja komennot puhtaalla Debian-koneella (vaatii `git`- ja `ansible`-paketit):

```bash
sudo apt update && sudo apt install -y git ansible
git clone [https://github.com/kaapotammisto/Debian-hardening.git](https://github.com/kaapotammisto/Debian-hardening.git)
cd Debian-hardening
ansible-playbook site.yml
```

Lähteet:
Ansible. s.a. Luettavissa:https://docs.ansible.com/projects/ansible/latest/collections/ansible/builtin/user_module.html. Luettu: 29.11.2026
git. S.a. Luettavissa:https://git-scm.com/cheat-sheet. Luettu 30.11.2026
Ansible. S.a. Luettavissa:https://docs.ansible.com/projects/ansible-core/devel/playbook_guide/playbooks_loops.html. Luettu: 30.11.2026
Ansible. S.a. Luettavissa:https://docs.ansible.com/projects/ansible/latest/collections/community/general/ufw_module.html. Luettu 30.11.2026
Claude prompt. Sonnet medium - Mitä laitan käyttäjäroolien sisään? 30.11.2026
Debian.org. S.a. Luettavissa:https://manpages.debian.org/testing/openssh-server/sshd_config.5.en.html. Luettu 30.11.2026
Oracle. S.a. Luettavissa:https://docs.oracle.com/en/operating-systems/oracle-linux/openssh/openssh-ModifyingOpenSSHServerConfigurationFiles.html. Luettu: 30.11.2026
Claude prompt. Sonnet medium. Mitä laitamme kovennuksen sisälle? 30.11.2026
Debian.org. S.a. Luettavissa:https://wiki.debian.org/PeriodicUpdates?pow_referer=. Luettu 30.11.2026
Howtoforge. S.a. Luettavissa:https://www.howtoforge.com/automatic-updates-debian-ubuntu/. Luettu 30.11.2026
Ubuntuserver. S.a. Luettavissa:https://ubuntu.com/server/docs/how-to/software/automatic-updates/. Luettu 30.11
