# Contacts - releases

This repository only holds the **released installers** of Contacts (the customer contact list that replaced
the Access Contact Database), on its [Releases](https://github.com/jeffls62/contactdb_releases/releases) page.
Each release also carries `latest.yml`, which installed copies read to update themselves.
No data, passwords or keys are ever stored here; the program's code is kept in a private repository.

**This is what updates the computers.** Installed copies of Contacts check here when they start and twice a
day, download a new version in the background and install it when Contacts restarts (Settings -> Updates:
Check Now, or turn it off). New versions are published from the install script with `-Publish`.
