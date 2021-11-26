# PostgreSQL
Aufsetzen der DB mit OHDSI Daten in Windows (linux analog):
## Variante 1
1. Donwload [PostgreSQL](https://content-www.enterprisedb.com/downloads/postgres-postgresql-downloads) installer und installieren. 
2. Download und unzip [omop_dump](https://cloudstore.zih.tu-dresden.de/index.php/s/5nb2NdiZzHGBYiP)
3. open terminal, navigate to c:\Program Files\PostgreSQL\14\bin
4. execute `pg_restore -h localhost -f "path to omop_dump file"`

## Variante 2 (Linux/Ubuntu)
1. PostgreSQL installieren: `sudo apt-get install postgresql`
2. Datenbanknutzer anlegen: `sudo -u postgres createuser -s $(whoami)`
    > $(whoami) lifert den aktuellen Benutzernamen
3. DB erstellen: `sudo -u postgres createdb db_name`
4. Download und unzip [omop_dump](https://cloudstore.zih.tu-dresden.de/index.php/s/5nb2NdiZzHGBYiP)
5. Dump laden: `psql db_name < absoluter Pfad zur omop_dump`
6. Passwort für Postgre-Nutzer anlegen (sonst kein Zugriff von z.B. localhost): 
    `psql ALTER ROLE $(whoami) WITH PASSWORD 'password';`
7. Verbinden mit der DB:
    * DB_name: OHDSI 
    * Nutzername: $(whoami)
    * Password: 'password'
    * Schema: p21_cdm 
    * Visulaisierung mit z.B. DBeaver

# OMOP-Stack - Docker
Aufsetzen des OMOP Stacks mit Docker. Postgres wird dazu nur im Container benötigt. Die Services werden nach außen auf den Standard Ports exposed. Dazu dürfen die Ports nicht von einer anderen Anwendung belegt sein.

Anleitung https://bildungsportal.sachsen.de/opal/auth/RepositoryEntry/25822101504/CourseNode/1633919792774819007/00_OMOP_Stack_aufsetzen.pdf
## Setup
1. install docker https://docs.docker.com/engine/install/ and docker-compose https://docs.docker.com/compose/install/
2. verify installation with `sudo docker run hello-world` and `docker-compose --version`
3. clone omop repository `git clone https://gitlab.ukdd.de/gruhlmirk/ohdsi-omop-v5-qb1.git` and `cd`
4. check if ports in docker-compose.yml are free. ex. `ss | grep ':5310\|:9876'` should return nothing
5. (follow readme.md) `docker-compose --env-file sample.env up -d` (sudo)
6. Initialize CDM Schema (large) `source sample.env && sudo docker run --rm -it --network=ohdsi-omop-v5_default   -e PGPASSWORD=$OHDSI_ADMIN_PASSWORD   -e PGUSER=ohdsi_admin_user   -e PGHOST=omopdb   -e PGDATABASE=ohdsi   -e WEBAPI_URL=http://miracum-webtools:8080/WebAPI   harbor.miracum.org/miracum-etl/omop/init:v3.0.0-rc.1-cdm5.3.1`
7. Verify http://localhost:9876/atlas



# ETL-Prozess

[VM-Datenbank](https://cloudstore.zih.tu-dresden.de/index.php/s/5nb2NdiZzHGBYiP)

[OMOP CMD](https://ohdsi.github.io/CommonDataModel/)

[CMD v5.4 Doku](http://ohdsi.github.io/CommonDataModel/cdm54.html)

[ETL creation best practices](https://www.ohdsi.org/web/wiki/doku.php?id=documentation:etl_best_practices)

[WhiteRabbit-Doku](http://ohdsi.github.io/WhiteRabbit/WhiteRabbit.html)  > v10.3 scheint nicht zu funtionieren

[RabbitInAHat-Doku](http://ohdsi.github.io/WhiteRabbit/RabbitInAHat.html)


# Entscheidungsbaum

# Tests
mit [PyTest](https://docs.pytest.org/en/6.2.x/)
um daraus eine [html zu generieren](https://pypi.org/project/pytest-html/)