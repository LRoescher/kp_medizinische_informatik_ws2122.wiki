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
  
# ETL-Prozess

[VM-Datenbank](https://cloudstore.zih.tu-dresden.de/index.php/s/5nb2NdiZzHGBYiP)

[OMOP CMD](https://ohdsi.github.io/CommonDataModel/)

[CMD v5.4 Doku](http://ohdsi.github.io/CommonDataModel/cdm54.html)

[ETL creation best practices](https://www.ohdsi.org/web/wiki/doku.php?id=documentation:etl_best_practices)

[WhiteRabbit-Doku](http://ohdsi.github.io/WhiteRabbit/WhiteRabbit.html)  > v10.3 scheint nicht zu funtionieren

[RabbitInAHat-Doku](http://ohdsi.github.io/WhiteRabbit/RabbitInAHat.html)


# Entscheidungsbaum