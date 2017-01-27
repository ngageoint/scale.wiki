# Development on Cloud9

Cloud 9 comes with built in support for PostGres / PostGIS databases, making development of Scale quite straight forward. If you wish to get up and running quickly the following commands can be used:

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
export DJANGO_SETTINGS_MODULE=scale.local_settings_dev.py
```