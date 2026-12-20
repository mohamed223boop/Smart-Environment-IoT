Smart Environment – IoT & Cloud Computing

1. Présentation

Smart Environment est une plateforme IoT simulant la supervision intelligente de trois salles. Elle collecte les données environnementales, analyse les mesures et contrôle automatiquement la ventilation selon les conditions détectées.

2. Architecture

Le système repose sur les composants suivants :

* Mosquitto : broker MQTT pour la communication entre les composants.
* Node-RED : traitement des données, règles de décision et supervision.
* Simulateur IoT : génération des mesures de trois salles.
* Passerelle IoT : validation et transmission des mesures.
* Actionneurs virtuels : simulation du contrôle des ventilateurs.
* SQLite : stockage local des mesures et événements.
* Dashboard 2.0 : visualisation des données et alertes.

3. Mesures surveillées

Chaque salle possède un identifiant et transmet :

* Température (°C)
* Humidité (%)
* CO₂ (ppm)

Les messages MQTT sont au format JSON et contiennent l’identifiant de la salle, l’horodatage et les mesures.

4. Règles de supervision

Trois états sont utilisés :

* Normal : conditions acceptables.
* Attention : dépassement d’un seuil de vigilance.
* Critique : dépassement d’un seuil critique.

Lorsque le CO₂ atteint 1000 ppm, la ventilation est activée. Elle est désactivée lorsque le CO₂ descend sous 800 ppm.

5. Installation et lancement

Prérequis : Docker Desktop et Docker Compose.

1. Configurer les variables d’environnement dans le fichier .env.
2. Démarrer les services :

docker compose up -d

3. Accéder à Node-RED :

http://localhost:1880

4. Accéder au Dashboard :

http://localhost:1880/dashboard

6. Persistance et sécurité

Les données SQLite sont stockées dans /data/iot.db, dans un volume Docker persistant.

Mosquitto utilise l’authentification MQTT et désactive l’accès anonyme. L’interface Node-RED utilise également une authentification.

Les identifiants sont configurés localement dans le fichier .env, qui ne doit pas être publié dans le dépôt Git.

7. Tests réalisés

* Démarrage des conteneurs Docker.
* Vérification de l’accès au Dashboard.
* Simulation des mesures des trois salles.
* Déclenchement d’une dégradation de CO₂.
* Activation automatique de la ventilation.
* Vérification de l’affichage des courbes et des alertes.
* Redémarrage des conteneurs et vérification de la présence du fichier SQLite.

8. Améliorations possibles

* Ajouter des graphiques historiques persistants après redémarrage.
* Améliorer les notifications d’alerte.
* Ajouter une interface de configuration des seuils.