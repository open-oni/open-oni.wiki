1. Copy the folder at open-oni/themes/default to open-oni/themes/<your-theme-name>
1. Edit open-oni/onisite/settings_local.py and include the following:  
`INSTALLED_APPS = (`  
    `'django.contrib.humanize',`  
    `'django.contrib.staticfiles',`  
    `'themes.<your-theme-name>',`  
    `'core',`  
`)`  
1. After making any changes to the files in your theme folder, you'll need to push the changes to the docker container. You can sync your changes into the docker container with the following docker command:  
    `docker exec -it openoni-dev manage collectstatic --noinput`
