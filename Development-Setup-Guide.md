# 1. Software Requirements
* Install the following
  * git
  * docker
  * docker-compose
* Alternatively, you can also install by downloading Docker Desktop
  * https://www.docker.com/products/docker-desktop/

* If installing via Homebrew, use the ff commands below
```
brew install git
brew install docker
brew install docker-compose
```

# 2. Local Repository Paths
* Clone `docker-compose-lamp` first
```
git clone git@github.com:Comaea-International/docker-compose-lamp.git
```
* Go into the directory and locate `www`
* Clone C10 and C11 projects into this folder
```
git clone git@github.com:Comaea-International/cakephp.git
git clone git@github.com:Comaea-International/laravel-api.git
git clone git@github.com:Comaea-International/react-mobile.git
git clone git@github.com:Comaea-International/react-web.git
```
* Your directory should look similar to this
```
{doc_root}
    | docker-compose-lamp
        | www
            | cakephp
            | laravel-api
            | react-mobile
            | react-web
```

# 3. Configurations
## CakePHP (Comaea 10)
* Follow guide to setup connection to database, symlinks to assets
* https://github.com/Comaea-International/cakephp/wiki/Development-Setup-Guide

## Laravel API (Comaea 11)
* Follow guide to setup connection to database
* https://github.com/Comaea-International/laravel-api/wiki/Development-Setup-Guide

# 4. Docker Settings
## Local Setup
### .env file
* For Windows, copy `.env.windows` into `.env` on main directory
```
cp setup/development/.env.windows .env
```
* For MacOS (with Intel processor), copy `.env.mac-intel` into `.env` on main directory
```
cp setup/development/.env.mac-intel .env
```
* For MacOS (with Apple Silicon Chip), copy `.env.mac-apple` into `.env` on main directory
```
cp setup/development/.env.mac-apple .env
```

### YAML file
* Under `setup/development` folder, copy the `docker-compose.yml` file and overwrite into the main directory.
```
cp setup/development/docker-compose.yml docker-compose.yml
```

## Server Setup
### Integration
```
cp setup/server/int/.env .env
cp setup/server/int/docker-compose.yml docker-compose.yml
```
* int-nr.m.comaea.com
* int-nr.m.comaea.se
* int-nr.m.syngenta.comaea.com
* int-nr.api.comaea.com
* int-nr.api.comaea.se
* int-nr.api.syngenta.comaea.com

## Custom paths
* If folder paths are not the same as Step2, edit `.env` file and update as needed.
```properties
CAKEPHP_DOCUMENT_ROOT={doc_root}/comaea
LARAVEL_DOCUMENT_ROOT={doc_root}/comaea/laravel-api
REACT_MOBILE_DOCUMENT_ROOT={doc_root}/comaea/react-mobile
REACT_WEB_DOCUMENT_ROOT={doc_root}/comaea/react-web
```

# 5. Run Docker Container
```
docker-compose up -d
```

# 6. Host File
* For Mac, add this entry to `/etc/hosts`
* For Windows, add this entry to `C:\Windows\System32\Drivers\etc\hosts`
```
127.0.0.1 dev.comaea.se
127.0.0.1:8000 dev.comaea-api.se
127.0.0.1:3000 dev.comaea11.se
127.0.0.1:3001 dev.m.comaea11.se
```
