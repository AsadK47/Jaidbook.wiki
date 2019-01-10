If the api key is not working and the build fails upon upload, you can use the following command to fix it.

travis encrypt $(heroku auth:token) --add deploy.api_key