Docker installation: `[Download Docker](https://www.docker.com/get-started)`

***

Run project: `docker-compose up`

Generate app key: `docker-compose exec app php artisan key:generate`

Cache config file: `docker-compose exec app php artisan config:cache`

Run migrate: `docker-compose exec app php artisan migrate`

Run seeding data: `docker-compose exec app php artisan db:seed`


***
Open browser with http://[your ip] and enjoy it!