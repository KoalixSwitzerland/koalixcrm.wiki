# koalixcrm Update from V0.13 to V1.11
## Support 
Like for the koalixcrm installation a certain level of server administration capabilities is also required for the udpate of the koalixcrm.
For support please visit my website: http://www.koalix.com to get more information about my services.

## Limitations
The update functionality is limited to V0.13 to V1.11, it is not possible (not tested) to update a koalixcrm of a non taged version to V1.11. The update must be done with a tagged version of V1.11 as well (do not use the master branch).
The update was tested with apache server and with postgresql database -  the description is therefore only for this platform.

## Before you update
As a result of my limited capabilities to test the update procedure on different platforms I it strongly recommended you do a proper backup of the koalixcrm folder and the database before you update to the new version.

# Update process
## Install django 1.11
## Uninstall mod_python
## Install libapache_mod_wsgi
## Update serverconfig for wsgi use
## Download django-filebrowser-no-grappelli
## Remove django-filebrowser
## Remove django-grappelli
## Update koalixcrm from git
## Run migrate-command
## Test
