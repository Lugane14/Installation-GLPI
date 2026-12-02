<div align="center">

# 🎫 Installation de GLPI sur une pile LAMP

**Debian 13 · Apache · MariaDB · PHP · GLPI 11.0.2 · GLPI Agent 1.7**

![Debian](https://img.shields.io/badge/Debian-13-18181f?style=flat-square&logo=debian&logoColor=white)
![GLPI](https://img.shields.io/badge/GLPI-11.0.2-ffd23f?style=flat-square)
![Statut](https://img.shields.io/badge/statut-termin%C3%A9-1d9e5f?style=flat-square)

</div>

---

## 🎯 Objectif

Installer la pile LAMP sur un serveur Debian, puis **GLPI**, l'outil qui gère les tickets de support et le parc informatique. Tester ensuite un ticket complet et l'inventaire automatique d'un PC.

| | |
|---|---|
| Contexte | Travaux pratiques, BTS SIO SISR, H3 Hitema |
| Date | Février 2026 |
| Serveur | `lugane.luciathe.lan` |
| Fiche complète | [lugane.fr · réalisation R1](https://lugane.fr/#realisations) |

## 🛠️ Étapes

| Partie | Ce que je fais |
|---|---|
| 1. Pile LAMP | Apache, nom du serveur, MariaDB sécurisée, base `db_glpi` + utilisateur dédié, PHP |
| 2. Installer GLPI | GLPI 11.0.2 + plugin glpiinventory 1.6.5, site Apache `glpi.conf`, droits `www-data` |
| 3. Configurer | Assistant web, extensions PHP manquantes, connexion à la base |
| 4. Utilisateurs | 4 profils : Sonic (Super-Admin), Shadow (Self-Service), Tails (Technicien), Knuckles (Observateur) |
| 5. Ticket | Shadow crée → Tails répond et demande validation → Shadow valide |
| 6. Inventaire | GLPI Agent envoie la fiche du PC au serveur |

## ⌨️ Commandes principales

```bash
root@lugane:~# apt install apache2 mariadb-server -y
root@lugane:~# echo lugane.luciathe.lan > /etc/hostname
root@lugane:~# mariadb-secure-installation
root@lugane:~# mariadb -u root -p
MariaDB [(none)]> CREATE DATABASE db_glpi;
MariaDB [(none)]> CREATE USER 'glpiuser'@'localhost' IDENTIFIED BY '••••••';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON db_glpi.* TO 'glpiuser'@'localhost';
root@lugane:~# apt install php php-mbstring php-curl php-gd php-xml php-intl php-bcmath php-zip php-mysql libapache2-mod-php -y
root@lugane:~# wget https://github.com/glpi-project/glpi/releases/download/11.0.2/glpi-11.0.2.tgz
root@lugane:~# tar -xzvf glpi-11.0.2.tgz && mv glpi /var/www/
root@lugane:~# a2dissite 000-default.conf && a2ensite glpi.conf && a2enmod rewrite
root@lugane:~# chown -R www-data:www-data /var/www/glpi
root@lugane:~# systemctl restart apache2.service
root@lugane:~# ./glpi-agent-1.7-linux-installer.pl
root@lugane:~# glpi-agent
```

## ✅ Ce que je sais faire

- Monter et sécuriser un serveur web LAMP
- Déployer une application web (GLPI)
- Gérer les accès avec des profils
- Suivre une demande de la création à la validation
- Inventorier le parc automatiquement

---

<div align="center">
<b>Lugane Luciathe</b> · BTS SIO option SISR · <a href="https://lugane.fr">lugane.fr</a>
</div>
