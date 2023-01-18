# 1. Software Requirements
Install the following
* git
* docker
* docker-compose

via Homebrew
```
brew install git
brew install docker
brew install docker-compose
```

# 2. Local Repository Paths
Clone repositories to their respective paths
* CakePHP `{doc_root}/comaea/cakephp`
* Laravel`{doc_root}/comaea/laravel-comaea-api`
* Docker `{doc_root}/docker-compose-lamp`

# 3. Docker Settings
## Choose version and copy `docker-compose.yml` file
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
CAKEPHP_DOCUMENT_ROOT={doc_root}/comaea/cakephp
LARAVEL_DOCUMENT_ROOT={doc_root}/comaea/laravel-comaea-api

HOST_MACHINE_IP_ADDRESS=127.0.0.1
```

# 4. Run Docker Container
```
docker-compose up -d
```

# 5. Host File
For Mac, add this entry to `/etc/hosts`
```
127.0.0.1 dev.comaea.se
127.0.0.1:8000 dev.comaea-api.se
```
