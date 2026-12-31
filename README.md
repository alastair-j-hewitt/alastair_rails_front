# alastair_rails_front

Use Ruby 3.3.14, Bundler 2.5.22, SQLite and a JavaScript runtime such as Node.js for production compression. Sprockets serves the JavaScript and CSS. There is no Yarn or Webpacker installation step.

## Local setup

Run these commands against a local database.

```sh
bundle install
bin/rails db:prepare
bin/rails test
bin/rails server
```

## Upgrade checks

The application uses Rails 8.1 with the existing Rails 5.2 configuration defaults. Test on a fresh checkout with the new Ruby version. Build production assets locally with a temporary key.

```sh
RAILS_ENV=production SECRET_KEY_BASE_DUMMY=1 bin/rails assets:precompile
```

Keep the real secret key and database settings outside the repository. Verify the production configuration in staging before deployment.
