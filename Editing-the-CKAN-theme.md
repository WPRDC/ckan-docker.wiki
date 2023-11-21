## Theme Development
1. Clone the [WPRDC CKAN theme repo](https://github.com/WPRDC/ckanext-wprdctheme) to the [`src`](https://github.com/WPRDC/ckan-docker/tree/master/src) directory of your development environment.
2. Make sure you have `wprdctheme` added to `CKAN__PLUGINS` in the [`.env`](https://github.com/WPRDC/ckan-docker/blob/master/.env.example) in your development environment.
3. Using `docker-compose.dev.yaml` will automatically load the theme from your `src` directory. (`docker compose up -f docker-compose.dev.yaml up`)
4. Make changes as necessary to the the theme.


## Publishing
1. Commit and push your changes to the repo.
2. On the production server, rebuild the `CKAN` image to pull the changes you pushed to GitHub and then deploy the new image.
```shell
sudo docker compose build --no-cache ckan
sudo docker compose up -d ckan
```
