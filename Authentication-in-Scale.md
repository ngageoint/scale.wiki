# Authentication in Scale

Scale has primarily been deployed behind a firewall or only available from behind the DCOS Admin UI. This limits the utility of Scale and so with version 6.0, we are enforcing authentication to all API endpoints. There are 2 levels of access that are recognized by Scale: Authenticated and Staff.

## Supported Authentication

Scale is built using Django and the Django Rest Framework. This allows for nearly limitless authentication mechanisms to be employed. Based on our current requirements, we've implemented support for the below listed options.

### Username / password

When the Scale scheduler is first deployed, an admin user will be created that has superuser permissions. The user's password will be written into `$MESOS_SANDBOX/admin-pass.txt`. A default password will be created on the first deployment or can be manually set using the `ADMIN_PASSWORD` environment variable.

### Token
### GEOAxIS



