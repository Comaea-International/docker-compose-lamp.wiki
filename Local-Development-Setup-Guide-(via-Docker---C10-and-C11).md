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
* Laravel `{doc_root}/comaea/laravel-api`
* React (Web) `{doc_root}/comaea/react-web`
* React (Mobile) `{doc_root}/comaea/react-mobile`
* Docker `{doc_root}/docker-compose-lamp`
  * branch to use: `dev-setup/comaea`

## Folder Structure
```
{doc_root}
    | comaea
        | cakephp
        | laravel-api
        | react-web
        | react-mobile
    | docker-compose-lamp
```
```
{doc_root}
    | docker-compose-lamp
        | www
            | cakephp
            | laravel-api
            | react-web
            | react-mobile
```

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
