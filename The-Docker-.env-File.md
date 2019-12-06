# Explanation of all Variables

A majority of the environment variables are used for the docker services that are not the tcs-frontend or tcs-service.

| Name | Purpose | Example Usage |
| ---- | ------- | ------------- |
| **ACCEPT_EULA** | Accept SQL Server License Agreement | 'Y' |
| **SA_Password** | SQL Server SA Account Password | Developer@90 |
| **Db:connectionString** | Connection String to SQL Server Container | Server=tcs-db;Database=tcs;User id=SA;Password=Develop@90 |
| **AppSettings:Secret** | The encryption key for encrypting JWT tokens Must be at least 32 characters | SuperSecretKeythatnoonewillEverKnow |
| **ASPNETCORE_ENVIRONMENT** | Running Environment for TCS .net core web api, Will use banner when ran in PRODUCTION | PRODUCTION |
| **banner:user** | Username used to connect to the Banner Api | banner_user |
| **banner:password** | Password for user connecting to the Banner Api | password@90 |
| **banner:api** | URL where the banner api is located at | https://banner.wvup.edu - 'Not the real url' |
| **REACT_APP_BACKEND** | URL of the TCS web api, MUST end in '/api/' | https://tcs.wvup.edu/api/ |
| **REACT_APP_TOKEN** | Used to pull out the JWT token from local-storage | SecretToken |
| **URL** | Domain name that will be issued a cert | wvup.edu |
| **VALIDATION** | The Kind of SSL Cert Validation that will be performed by LetsEncrypt Container | http |
| **STAGING** | Boolean value if this is a staging server | FALSE |
| **ONLY_SUBDOMAINS** | Boolean value if letsencrypt should issue certs for only the subdomains or not | TRUE |
| **SUBDOMAINS** | A list or single value of subdomains to issue certs for | tcs |
| **EMAIL** | Email address of maintainer of SSL Certs | itGuy@gmail.com |

All environment variables for [microsoft/mssql-server-linux] (https://hub.docker.com/_/microsoft-mssql-server)

SideNote: Microsoft changed their image name so different name but same variables

All environment variables for [linuxserver/letsencrypt](https://hub.docker.com/r/linuxserver/letsencrypt/)

All environment variables for [watchtower](https://containrrr.github.io/watchtower/arguments/)