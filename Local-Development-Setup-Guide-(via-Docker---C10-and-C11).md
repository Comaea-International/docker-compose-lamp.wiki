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

# 3. Docker Settings
## Choose a version and copy `docker-compose.yml` file
In the `docker-compose-lamp` directory, under `setup/c11` folder
* Copy `docker-compose.yml` and overwrite into main directory

## Choose version and copy `.env` file
* for Windows
  * Copy `sample-comaea-c10-c11-win.env` into `.env` on main directory
* for MacOS - Intel (TODO)
  * Copy `sample-comaea-c10-c11-mac-intel.env` into `.env` on main directory
* for MacOS - Apple Silicon
  * Copy `sample-comaea-c10-c11-mac-apple.env` into `.env` on main directory

## Edit `.env` and update as needed
```
CAKEPHP_DOCUMENT_ROOT={doc_root}/comaea
LARAVEL_DOCUMENT_ROOT={doc_root}/comaea/laravel-api
REACT_WEB_DOCUMENT_ROOT={doc_root}/comaea/react-web
REACT_MOBILE_DOCUMENT_ROOT={doc_root}/comaea/react-mobile

HOST_MACHINE_IP_ADDRESS=127.0.0.1
```

# 4. Run Docker Container
```
docker-compose up -d
```

# 5. Host File
* For Mac, add this entry to `/etc/hosts`
* For Windows, add this entry to `C:\Windows\System32\Drivers\etc\hosts`
```
127.0.0.1 dev.comaea.se
127.0.0.1:8000 dev.comaea-api.se
```
