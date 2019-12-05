# Deploying TCS

[Deployment Diagram](https://drive.google.com/open?id=17qzPnlc7n_bb96ZpMGPbyVufibGm8vxI)

## .env File

| Name | Purpose | Example Usage |
| ---- | ------- | ------------- |
| **ACCEPT_EULA** | Accept SQL Server License Agreement | 'Y' |
| **SA_Password** | SQL Server SA Account Password | Developer@90 |
| **Db:connectionString** | Connection String to SQL Server Container | Server=tcs-db;Database=tcs;User id=SA;Password=Develop@90 |
| **ASPNETCORE_ENVIRONMENT** | Running Environment for TCS .net core web api, Will use banner when ran in PRODUCTION | PRODUCTION |
| **REACT_APP_BACKEND** | URL of the TCS web api, MUST end in '/api/' | https://tcs.wvup.edu/api/ |
| **REACT_APP_TOKEN** | Used to pull out session token from local-storage | SecretToken |
| **URL** | Domain of the server that is receiving an SSL cert | wvup.edu |
| **VALIDATION** | The Kind of SSL Cert Validation that will be performed by LetsEncrypt Container | http |
| **STAGING** | Boolean value of if this is a staging server | FALSE |
| **ONLY_SUBDOMAINS** | Boolean value if letsencrypt should issue certs for only the subdomains or not | TRUE |
| **SUBDOMAINS** | A list or single value of subdomains to issue certs for | tcs |
| **EMAIL** | Email address of maintainer of SSL Certs | itGuy@gmail.com |

## Example of Production .env file being used on server at tcs.wvup.edu
ACCEPT_EULA=Y

SA_PASSWORD=SUPERSECUREPASSWORD@90

Db:connectionString=Server=tcs-db;Database=tcs;User Id=SA;Password=SUPERSECUREPASSWORD@90

AppSettings:Secret=randomGUID_d1e275af-4c9d-4acf-aafd-8aa45161ab62

ASPNETCORE_ENVIRONMENT=PRODUCTION

REACT_APP_BACKEND=https://tcs.wvup.edu/api/

REACT_APP_TOKEN=secretToken_4134678

URL=wvup.edu

VALIDATION=http

STAGING=FALSE

ONLY_SUBDOMAINS=TRUE

SUBDOMAINS=tcs

EMAIL=itGuy@wvup.edu

# Steps for Deployment on server tcs.wvup.edu
1. Clone this repo into a directory on the server
1. Create a file called '.env' at root of project directory (Must be next to docker-compose.Production.yml file)
1. Make the following directory structure at the root of the app -> config/nginx/site-confs
1. Copy the file nginx/devtcs.levibutcher.com.conf to nginx/tcs.wvup.edu
1. Open nginx/tcs.wvup.edu and change anywhere that has devtcs.levibutcher.com with tcs.wvup.edu
1. Copy the file nginx/tcs.wvup.edu into config/nginx/site-confs
1. Run docker-compose -f docker-compose.Production.yml -d

Check for successful deployment by going to https://tcs.wvup.edu and you should see the Welcome screen for signing in.