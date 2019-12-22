# Deploying TCS

### Helpful Links

[Deployment Diagram](https://drive.google.com/open?id=17qzPnlc7n_bb96ZpMGPbyVufibGm8vxI)

Refer to the [Docker .env file](https://github.com/LeviButcher/wvup-tcs/wiki/The-Docker-.env-File) page for an explanation of all variables.

**Important:** While setting things up, Keep the env var `STAGING` set to true. Until you know everything is working (Being able to reach the frontend). Letencrypt has a rate limit for the number of times you can request a certificate, while testing you may reach that limit but you are fine as long as `STAGING=TRUE` in the .env file

# Steps for Production Deployment on server tcs.wvup.edu
1. Clone this repo into a directory on the server
1. Create a file called '.env' at root of project directory (Must be next to docker-compose.Production.yml file)
1. Open the .env file and fill in with the [required variables](https://github.com/LeviButcher/wvup-tcs/wiki/Deployment-Process#example-of-production-env-file-being-used-on-server-at-tcswvupedu)
1. Make a copy of nginx/devtcs.levibutcher.com.conf and rename that copy nginx/tcs.wvup.edu
   * `cp nginx/devtcs.levibutcher.com.conf nginx/tcs.wvup.edu`
1. Open nginx/tcs.wvup.edu and change anywhere that has 'devtcs.levibutcher.com' with 'tcs.wvup.edu'
1. Make the following directory structure at the root of the app -> config/nginx/site-confs
   * `mkdir -p config/nginx/site-confs`
1. Copy the file nginx/tcs.wvup.edu into config/nginx/site-confs
   * `cp nginx/tcs.wvup.edu config/nginx/site-confs`
1. Run `docker-compose -f docker-compose.Production.yml -d`
   * Run `docker-compose -f docker-compose.Production.yml` to see the output of all the containers. Good way to check that everything is working.

Check for successful deployment by going to https://tcs.wvup.edu and you should see the Welcome screen for signing in.
You may see 'nginx bad gateway' if you check immediately, give it a minute for everything to spin up and refresh the page. 

## Example of Production .env file being used on server at tcs.wvup.edu
```Properties
POSTGRES_USER=SA

POSTGRES_PASSWORD=SUPERSECUREPASSWORD@9000

POSTGRES_DB=tcs

Db:connectionString=Host=tcs-db;Database=tcs;Username=SA;Password=SUPERSECUREPASSWORD@9000

AppSettings:Secret=randomGUID_d1e275af-4c9d-4acf-aafd-8aa45161ab62

ASPNETCORE_ENVIRONMENT=PRODUCTION

banner:user=16346879

banner:password=4687975431

banner:api=https://banner.wvup.edu

REACT_APP_BACKEND=https://tcs.wvup.edu/api/

REACT_APP_TOKEN=secretToken_4134678

URL=wvup.edu

VALIDATION=http

STAGING=FALSE

ONLY_SUBDOMAINS=TRUE

SUBDOMAINS=tcs

EMAIL=itGuy@wvup.edu
```
## Useful Docker Commands

`docker-compose down` will stop the containers all at once if ran beside the compose file

`docker network prune` will remove all unused networks from docker. (Sometimes the network created by compose isn't remove so this will remove it)

`docker container prune` will remove all unused containers. (Sometimes a container will be dangling, this will remove it)

`docker volume prune` will remove all unused volumes. (This will wipe out the database so be careful here, but if you need to wipe it this is what you should run.)