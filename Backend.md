# PostgreSQL
Aufsetzen der DB mit OHDSI Daten in Windows (linux analog):
1. Donwload PostgreSQL installer und installieren. https://content-www.enterprisedb.com/downloads/postgres-postgresql-downloads
2. Download und unzip https://cloudstore.zih.tu-dresden.de/index.php/s/5nb2NdiZzHGBYiP
3. open terminal, navigate to c:\Program Files\PostgreSQL\14\bin
4. execute >>pg_restore -h localhost -f "path to omop_dump file"
# ETL-Prozess

[VM-Datenbank](https://cloudstore.zih.tu-dresden.de/index.php/s/5nb2NdiZzHGBYiP)

[OMOP CMD](https://ohdsi.github.io/CommonDataModel/)

[CMD v5.4 Doku](http://ohdsi.github.io/CommonDataModel/cdm54.html)

[ETL creation best practices](https://www.ohdsi.org/web/wiki/doku.php?id=documentation:etl_best_practices)

[WhiteRabbit-Doku](http://ohdsi.github.io/WhiteRabbit/WhiteRabbit.html)  > v10.3 scheint nicht zu funtionieren

[RabbitInAHat-Doku](http://ohdsi.github.io/WhiteRabbit/RabbitInAHat.html)


# Entscheidungsbaum