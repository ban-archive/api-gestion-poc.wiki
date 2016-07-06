**Warning, ceci est un pas-à-pas qui fait certains raccourcis pour les besoins de l'exercice, il est important qu'avant toute ouverture au public un administrateur système ait pris la main sur le serveur (fail2ban, monitoring, etc.)**

Ce pas-à-pas est dédié à une machine Linux, par exemple une Debian ou Ubuntu Server.

1. Installer les dépendances système

        sudo apt install python3.5 python3.5-dev python-virtualenv wget nginx uwsgi uwsgi-plugin-python3 postgresql-9.5 postgresql-9.5-postgis-2.2 git


1. Créer un user Unix dédié

        sudo useradd -N ban

1. Créer un dossier de déploiement

        sudo mkdir /srv/ban

1. Créer un virtualenv et l'activer

        virtualenv /srv/ban/venv --python=/usr/bin/python3.5
        source /srv/ban/venv/bin/activate

1. Cloner le code source de l'API

        git clone https://github.com/BaseAdresseNationale/ban /srv/ban/src/

    Note: les sources seront dans le dossier /srv/ban/src/

1. Installer les dépendances python

        pip install -r /srv/ban/src/requirements.txt

1. Créer un user Postgresql (avec le même nom que le user Unix pour utiliser la connexion locale sans mot de passe)

        sudo -u postgres createuser ban

[TO BE CONTINUED…]