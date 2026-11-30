# Shopping Cart Infra

Runs the whole shopping cart stack locally with one command: React front end, GraphQL API, MongoDB and Mongo Express, wired together with Docker Compose.

| Service | Image or source | Port |
| --- | --- | --- |
| `front` | [shopping-cart-front](https://github.com/evaldosantos/shopping-cart-front) (React, Apollo Client) | 3001 |
| `api` | [shopping-cart-back](https://github.com/evaldosantos/shopping-cart-back) (Express, GraphQL, Mongoose) | 4001 |
| `mongo` | `mongo` | 27017 |
| `mongo-express` | `mongo-express` (database admin UI) | 8081 |

## Run it

```bash
git clone --recurse-submodules https://github.com/evaldosantos/shopping-cart-infra.git
cd shopping-cart-infra
docker-compose up
# load the sample products
docker exec -i shopping-cart-db sh -c "mongorestore --archive" < ./database.dump
```

Then open http://localhost:3001.

## Why submodules

Front end, API and infrastructure live in separate repositories, each with its own history, dependencies and build. This repository pins a version of each one as a git submodule and only describes how they run together. A monorepo with Yarn workspaces was the alternative; separate repos made it easier to deploy each part on a different free hosting service.
