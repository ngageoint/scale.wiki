Cloud 9 comes with built in support for PostGres / PostGIS databases, making development of Scale quite straight forward. If you wish to get up and running quickly with a hosted Cloud 9 environment, the following commands can be used with `scale` as your CWD:

```bash
# Clean up old Postgres and install 9.4 version
sudo service postgresql stop
sudo apt-get --purge remove -y postgresql\*
sudo su -c 'echo "deb http://apt.postgresql.org/pub/repos/apt/ trusty-pgdg main" > /etc/apt/sources.list.d/pgdg.list'
sudo apt-get update
wget --quiet -O - https://www.postgresql.org/media/keys/ACCC4CF8.asc | sudo apt-key add -
sudo apt-get install -y --force-yes  postgresql-9.4 postgresql-contrib-9.4 postgresql-9.4-postgis-2.3
sudo sed 's^local   all             all                                     peer^local   all             all                                     trust^g' -i /etc/postgresql/9.4/main/pg_hba.conf

# This will work on Ubuntu 16+
sudo systemctl enable postgresql
sudo systemctl start postgresql
# This will work on Ubuntu 14.04
sudo service postgresql start

# Install all python dependencies (gotta pin setuptools due to errors during pycparser install)
sudo apt-get install build-essential libssl-dev libffi-dev python-dev
sudo pip install -U pip
sudo pip install setuptools==33.1.1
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