



docker-compose
* docker-compose up --build
* restart policy
1. no - 
1. always
1. on-failure
1. unless-stopped - always restart unless we forcibly stop it


# real project

* install node - sudo apt install nodejs
* install react app creator - npm install -g create-react-app 
* generate app - create-react-app frontend
* start a dev server - npm run start 
* test the project - npm run test
* build a production version of the app - npm run build 


docker volume
```
docker run -p -v /app/node_modules -v $(pwd):/app image_id  
```
* using docker compose