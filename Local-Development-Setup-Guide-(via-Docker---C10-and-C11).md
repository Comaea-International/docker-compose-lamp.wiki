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
In the `docker-compose-lamp` directory
* Edit `.env` and update as needed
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
Add this entry to `/etc/hosts`
```
127.0.0.1 dev.comaea.se
127.0.0.1:8000 dev.comaea-laravel.se
```

# 6. CakePHP Configuration
## Configuration files
Edit and make copies from default files
* `{doc_root}/comaea/cakephp/authorize/db.php`
* `{doc_root}/comaea/cakephp/authorize/config.php`
* `{doc_root}/comaea/cakephp/authorize/authorize.php`
* `{doc_root}/comaea/cakephp/CAKEPHP.BASE/app/config/database.php`
* `{doc_root}/comaea/cakephp/CAKEPHP.BASE/app/config/local.php`
* `{doc_root}/comaea/cakephp/inc/Database/Database.php`

## Assets
Copy and unzip assets to root directory
* `user_images`
* `user_logo`
* `user_photo`

## Symbolic Links
Create symbolic links from each branch to the main assets folder
```
ln -s {doc_root}/comaea/user_images {doc_root}/comaea/cakephp/images
ln -s {doc_root}/comaea/user_logo {doc_root}/comaea/cakephp/logo
ln -s {doc_root}/comaea/user_photo {doc_root}/comaea/cakephp/photo
ln -s {doc_root}/comaea/storage {doc_root}/comaea/cakephp/storage
ln -s {doc_root}/comaea/equipment_photo {doc_root}/comaea/cakephp/equipment_photo
```

# PHP Configuration (OBSOLETE)
Enable these modules/features in PHP via php.ini
```
short_open_tag = On
```