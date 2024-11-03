# Document overview
This document contain step by step instruction on how to connect your DB to the unison platform and start working. Follow it and message us with slack if any questions. [Click here](https://join.slack.com/t/unisoncommunity/shared_invite/zt-2p75t4fhc-Kiksdz2sf19zjYi_JVHzNg) to join unison slack community. 

# Instruction
## Create data repository
1. Go to the converter section from main menu
1. Click on "ADD EXISTING REPOSITORY" button on the right top corner of the screen  
...system will open repository creation screen.  
1. Insert name of the repository.  
1. Insert 6 symbol unique code.  
1. Click create.  
...system will open "data repositories" page with the list of repositories. 
1. Click on RUNNERS button
1. Click on "ADD RUNENR"  
...system will create runner at the unison platform
1. Click on three dots button and then "copy token" 

## Download runner to working environment
1. Click on "how to install button"  
... will be opened github repository
1. Click on "code" button and download .zip
1. Upload runner to environment with an access to database
1. Extract .zip

### requirements to environment
- Docker version 24+
- Network access to app.hyperuniosn.com
- Network access to source DB

## Set up runner
- Open extracted folder with IDE
- Find config-dist.yaml and delete "-dist" part from the name of the file
- Open file
- Find agent_token and copy it form the runner at the platform (

## Scan database

