# To be replaced

These deploy scripts are a short term solution and should be replaced with a git pull solution. This is here for reference.

# Why scripts?

To use a git pull solution, we need a git repository for the webpack build of the project, and I'm not sure it would be the most elegant solution as it may not be as simple as a merge request and a git pull. A Jenkins type of pipeline would probably suffice but is not simple or well documented (to my knowledge) for react projects at this time (perhaps it would be simpler if we ejected from create react app). To save time and complication, these scripts can achieve the results we want.

# Scripts

Deploy script is run by running `yarn deploy-prod` or `yarn deploy-staging` from the react project in the same place as `package.json`. Note the custom entries we have entered in package.json that tell yarn to simply run the scripts below from this folder:

```
  "scripts": {
    "start": "react-app-rewired start",
    "build": "react-app-rewired build",
    "test": "react-app-rewired test",
    "eject": "react-scripts eject",
>    "deploy-staging": "bash ~/scripts/pro_deploy_staging.sh",
>    "deploy-prod": "bash ~/scripts/pro_deploy_prod.sh",
    "storybook": "start-storybook -p 9009 -s public",
    "build-storybook": "build-storybook -s public",
    "majestic": "npx majestic"
  },
```

The deployment bash scripts simply build the project and use the `scp` command to copy the files to the server. It then runs the server side deploy script which makes a copy of the current running build and then replaces the whole build folder with the most recently uploaded build (e.g. `/var/www/pro.conxtd.com/tmp`, see script below). This should be replaced by some kind of git build syncing service at some point.

Deploy script for live and staging is as follows:

`pro_deploy_prod.sh`
```
#!/bin/bash

### PRODUCTION DEPLOY SCRIPT ###

# Jupiter
SERVER_IP=178.62.59.32

echo "Are you sure you want to deploy to production? (public_html_bak) y/n"

read input

if [[ $input != y ]]
then
exit 0
fi


if [[ ! -f package.json ]]
then
    echo "This doesn't appear to be a valid react project. Please run this command from your react project!"
    exit
fi

read -r -p "Rebuild? [y/N] " response
if [[ "$response" =~ ^([yY][eE][sS]|[yY])+$ ]]
then
    # Build fresh copy
    yarn run build
fi

if [[ ! -f build/index.html ]] ; then
    echo '"build/index.html" is missing! Aborting deploy. There may be an error in your react project'
    exit
fi

# Copy files to server
scp -r ./build/* kirt@$SERVER_IP:/var/www/pro.conxtd.com/tmp

# Run deployment command on server
ssh kirt@$SERVER_IP 'bash ~/scripts/server_deploy.sh'
```

___

`pro_deploy_staging.sh`
```
#!/bin/bash

### STAGING DEPLOY SCRIPT ###

# Now Saturn
SERVER_IP=178.62.84.41

PORT=22

if [[ ! -f package.json ]]
then
    echo "This doesn't appear to be a valid react project. Please run this command from your react project!"
    exit
fi

read -r -p "Rebuild? [y/N] " response
if [[ "$response" =~ ^([yY][eE][sS]|[yY])+$ ]]
then
    # Build fresh copy
    yarn run build
fi

if [[ ! -f build/index.html ]] ; then
    echo '"build/index.html" is missing! Aborting deploy. There may be an error in your react project'
    exit
fi

# Copy files to server
scp -P $PORT -r ./build/* kirt@$SERVER_IP:/var/www/html/pro-staging.conxtd.com/tmp

# Run deployment script on server
ssh -p $PORT kirt@$SERVER_IP 'bash ~/scripts/server_deploy.sh'
```

`~/scripts/server_deploy.sh`
> Deploy script server side. Called by local deploy script, moves current public_html into public_html_bak, which can be reverted with revert.sh and moves tmp (new deploy) into public_html. Also creates a timestamped deploy folder so we can revert to any deploy based on timestamp.
```
TIMESTAMP=$(date "+%Y.%m.%d__%H.%M_%Ss")
DEPLOY_FOLDER=/var/www/pro.conxtd.com/deploys/$TIMESTAMP

PRO_FOLDER=/var/www/pro.conxtd.com

#cd /var/www/pro.conxtd.com/tmp

# Remove current backup
rm -rf /var/www/pro.conxtd.com/public_html_bak/*

# Backup public_html
mv $PRO_FOLDER/public_html/* $PRO_FOLDER/public_html_bak/

# Move new files
mv $PRO_FOLDER/tmp/* $PRO_FOLDER/public_html/

# Make a copy of this deployment so we can roll back
mkdir $DEPLOY_FOLDER

cp -r $PRO_FOLDER/public_html/* $DEPLOY_FOLDER/

# Clean up tmp
rm -rf /var/www/pro.conxtd.com/tmp/*
```