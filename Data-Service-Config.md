
The Data Service configuration file is located at `~/.wiregost/data-service/config.yaml`

#### Database

By default, database user, dbname and password are set, for first time use. You can change them
either before setting up the database, or after if need to connect to another DB.

* db_name: "wiregost_db"
* db_user: "wiregost"
* db_password: "wiregost"

#### Data Service

You can change the host and port on which the Data Service is listening, as well as the URL (not recommended, need to check the code for this)

* address: "localhost"
* port: 8001
* url: "/"
