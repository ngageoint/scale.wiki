Cloud 9 comes with built in support for PostGres / PostGIS databases, making development of Scale quite straight forward. If you wish to get up and running quickly with a hosted Cloud 9 environment, run the following commands can be used:

```bash
sudo apt-get update
sudo apt-get install -y postgresql postgresql-contrib postgis postgresql-9.3-postgis-2.1
sudo pip install -r pip/build_linux.txt

cat << EOF > database-commands.sql
CREATE USER scale PASSWORD 'scale' SUPERUSER;
CREATE DATABASE scale OWNER=scale;
EOF
psql -f database-commands.sql
psql scale -c 'CREATE EXTENSION postgis'

cat << EOF >> scale/local_settings_dev.py
POSTGIS_TEMPLATE = 'template_postgis'

# Example settings for using PostgreSQL database with PostGIS.
DATABASES = {
    'default': {
        'ENGINE': 'django.contrib.gis.db.backends.postgis',
        'NAME': 'scale',
        'USER': 'scale',
        'PASSWORD': 'scale',
        'HOST': 'localhost',
        'PORT': '5432',
        'TEST': {'NAME': 'test_scale'},
    },
}
EOF
export DJANGO_SETTINGS_MODULE=scale.local_settings_dev
```

If you opt to run a self-hosted Cloud 9 SSH environment you will need to take note of the following changes: 

 - This command ties directly to the Ubuntu version (14.04 in this case):
   
   ```
   sudo apt-get install -y postgresql postgresql-contrib postgis postgresql-9.3-postgis-2.1
   ```
   - For Ubuntu 16.04, your will likely need to use this line instead: 
      
      ```
      sudo apt-get install -y postgresql postgresql-contrib postgis postgresql-9.5-postgis-2.1
      ```

- These two lines assume your user account is a postgres superuser: 
   
   ```
   psql -f database-commands.sql
   psql scale -c 'CREATE EXTENSION postgis'
   ```
   - This is most likely not the case on a self-hosted setup, so to run the ```.sql``` file do the following:
      
      ```
      sudo su - postgres
      /path/to/database-commands.sql
      exit
      ```