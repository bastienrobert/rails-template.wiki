## What's inside
- DBMS : Using PG for production & sqlite3 for development
- Server : using Puma
- Unit tests : using rspec
- Gem rb-readline : Fix errors in rails console
- Gem rails-erd : Generate a database'PDF ERD
- Gem 12-factor in production : useful to deploy the app with Heroku & Dokku

Automatically get Ruby & Rails version, generate a Procfile (Heroku & Dokku deployment).

It disable config.assets.debug : bugs in development (asset pipe compilation).

### Local_env
It setup local_env file in config/. In this file, you can setup all your local variables, like :
```
MY_VARIABLE: 'VALUE'
OTHER_KEY: 'VALUE'
```
And you can call it from anywhere like it :
```
ENV["MY_VARIABLE"]
```

### Meta tags
Default meta tags are stored in config/meta.yml & are initialized on server launch. If you want to change these vars, please reload the server.

Then, you can attribute special meta tags on specific pages (it's recommended to boost your SEO) in top of your view, like this :
```
<% content_for :meta_title, "YOUR PAGE TITLE" %>
<% content_for :meta_description, "YOUR PAGE DESCRIPTION" %>
<% content_for :meta_image, "YOUR PAGE IMAGE" %>
```
