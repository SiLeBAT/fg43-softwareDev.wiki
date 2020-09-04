This is the library used to handle configuration [node-config](https://github.com/lorenwest/node-config).
Please see the documentation regarding naming and loading of configuration files.

|key|environment variable (used for overriding config value in file)|description|
|----|----|----|
|appName||Application name|
|server.port|MIBI_NODE_PORT|port number the server will run on|
|server.jwtSecret|MIBI_JWT_SECRET| Our little JWT secret...psssst...|
|server.apiUrl|MIBI_API_URL|Protocol, host & port for back-end services |
|server.logLevel|MIBI_LOG_LEVEL|the log level the server should be logging under|
|dataStore.connectionString|MIBI_DB_CONNECTION| the databsse connection string|
|dataStore.dataDir|MIBI_DATA_DIR|the data directory containing the ADV data files|
|mail.fromAddress|||
|mail.replyToAddress|||
|knime.user||knime user|
|knime.pass||knime user password|
|knime.urlJobId|||
|knime.urlResult|||
|supportContact|MIBI_SUPPORT_CONTACT|email of customer support|
|jobRecipient|MIBI_JOB_RECIPIENT| Recipient of the submitted datasets|
|login.threshold||number of failed logins before login delay occurs|
|login.secondsDelay||duration of login delay in seconds|