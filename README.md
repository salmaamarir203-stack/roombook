# RoomBook

API de reservation de salles (Flask, PostgreSQL, Redis, nginx), entierement conteneurisee.

## Lancement en trois commandes

    git clone https://github.com/salmaamarir203-stack/roombook.git && cd roombook
    copy .env.example .env
    docker compose up -d --build

Sous Linux ou macOS, remplacer `copy` par `cp`. Modifier les valeurs du `.env` si besoin.

## Test

    curl http://localhost:8000/salles

## Adminer (optionnel)

    docker compose --profile outils up -d

Puis ouvrir http://localhost:8080 (serveur : db).

## Arret

    docker compose down 
## Endpoints 
- GET /salles : liste des salles 
- POST /reservations : creer une reservation 
