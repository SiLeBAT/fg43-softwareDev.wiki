## Automated Deployment

Automated deployment of the MiBi-Portal and the FCL-Portal is done by our Jenkins server.
**FCL-Portal**

1. fcl-client qa pipeline - for the FCL-Portal client on the QA server (build triggered periodically)
2. fcl-server qa pipeline - for the FCL-Portal server on the QA server (build triggered periodically)
3. fcl-client audit pipeline - for the FCL-Portal client on the audit server (build triggered periodically)
4. fcl-server audit pipeline - for the FCL-Portal server on the audit server (build triggered periodically)
5. fcl data - for deploying the master data to the FCL backend database (build triggered manually)


The Pipeline scripts (filename: Jenkinsfile) are cloned by the Jenkins server from the pipelines repository found on our GitLab Server & then executed.  For the details please refer to the Jenkinsfile in the pipelines repository under the corresponding projects directory.

## Manual Deployment (if still applicable)

### create archives, local:

* mibi-portal-client (develop)

  `$ npm install`

  `$ npm run build:qa`

  `tar -czvf public_xx_xx_xxxx.tar.gz public`


* mibi-portal-server (develop)

  `$ npm install`

  `$ npm run build:qa`

  
  `$ tar --exclude='mibi-portal-server/node_modules' -czvf mibi-portal-server_xx_xx_xxxx.tar.gz mibi-portal-server`


* if it concerns: move archives to win


* from win copy archives to <intermediate server> with e.g. winscp


* from <intermediate server> copy both archives to the web server machine:

  `$ scp mibi-portal-server_xx_xx_xxxx.tar.gz public_xx_xx_xxxx.tar.gz xxx@<web_server>:/...`


### on the web server machine


Currently the app is running under a user account. We need to get nodejs and mongodb installed globally
in order to run the app systemwide.

Installation dir:


* If not yet done:

  `$ sudo npm install -g forever`

  Install and start MongoDB


* backup old mibi-portal-server to save conf.json:

  `$ mv mibi-portal-server mibi-portal-server.bck`


* unpack archives:

  `$ tar -xzvf mibi-portal-server_xx_xx_xxxx.tar.gz`

  `$ cd mibi-portal-server`

  `$ npm install`

  `$ npm run build:qa`


* in folder mibi-portal-server copy public archive to lib/ui/server/


* in folder mibi-portal-server copy config json files from the backup folder to config and possibly adjust them


* in folder mibi-portal-server/lib/ui/server

  `tar -xzvf public_xx_xx_xxxx.tar.gz`


* in folder mibi-portal-server

  `$ NODE_ENV={$environment} forever -l path/to/logfile start lib/main.js`

where {$environment} is one of QA or PRODUCTION & path/to/logfile us the path to the logfile

* follow log file

  `$ forever list`

  `$ tail -f <path_to_logfile>`

* Announce new deploy on the usual channels e.g. email, slack, etc






