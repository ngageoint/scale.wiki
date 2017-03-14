Cloud 9 comes with built in support for PostGres / PostGIS databases, making development of Scale quite straight forward. If you wish to get up and running quickly with a hosted Cloud 9 environment, the following commands can be used with `scale` as your CWD:

```bash
sudo apt-get update
sudo apt-get install -y postgresql postgresql-contrib postgresql-9.3-postgis-2.1
# This will work on Ubuntu 16+
sudo systemctl enable postgresql
sudo systemctl start postgresql
# This will work on Ubuntu 14.04
sudo service postgresql start

sudo pip install -r pip/build_linux.txt

cat << EOF > database-commands.sql
CREATE USER scale PASSWORD 'scale' SUPERUSER;
CREATE DATABASE scale OWNER=scale;
EOF
sudo su postgres -c "psql -f database-commands.sql"
sudo su postgres -c "psql scale -c 'CREATE EXTENSION postgis'"

cp scale/local_settings_dev.py scale/local_settings.py
cat << EOF >> scale/local_settings.py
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

# Load up database with schema migrations to date and fixtures
python manage.py migrate
python manage.py load_all_data
```