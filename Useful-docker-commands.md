List all running docker containers:
`docker ps`

Restart otree container after changing the project
`docker-compose restart otree`

Attach to the running otree container console
`docker attach otree_otree_1`

Start a new console in the otree container
`docker exec -it otree_otree_1 bash`

Start a new console in the database container
`docker exec -it otree_database_1 bash`