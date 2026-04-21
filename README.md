Comment lancer la stack ?
entrer dans votre terminal :
docker compose up -d

Ports de chaque service :
database : 3306:3306
app : 8080:80
phpmyadmin : 8081:80
SMTP : 1025:1025
HTTP : 8025:8025

Comment importer la BDD ?
changer le fichier .env.example en .env
modifier les variables d'environnement

Comment restaurer la BDD ?
entrer dans votre terminal :
docker compose down -v
docker compose up -d