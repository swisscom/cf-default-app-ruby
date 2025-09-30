# CF Default App Ruby

[![License](https://img.shields.io/github/license/swisscom/cf-default-app-ruby)](LICENSE)
[![Hacktoberfest](https://img.shields.io/badge/Hacktoberfest-Ready-orange?logo=hacktoberfest)](https://hacktoberfest.com/)
[![Ruby](https://img.shields.io/badge/Ruby-2.7+-red?logo=ruby)](https://www.ruby-lang.org/)

> This is the default Ruby app pushed to the **Swisscom Application Cloud** when no source code is provided.  
> Built with [Sinatra](http://sinatrarb.com/).

---

## 🚀 Features

- Minimal Sinatra-based Ruby app
- Cloud Foundry ready (`cf push`)
- Simple structure — ideal for testing and demos

---

## 📦 Prerequisites

To run this app locally, ensure you have:

- [Ruby](https://www.ruby-lang.org/en/downloads/) (2.7 or higher recommended)
- [Bundler](https://bundler.io/) (`gem install bundler`)
- [Cloud Foundry CLI](https://docs.cloudfoundry.org/cf-cli/install-go-cli.html) (for cloud deployment)

---

## 🖥️ Run Locally

```bash
# Clone the repository
git clone https://github.com/swisscom/cf-default-app-ruby.git
cd cf-default-app-ruby

# Install dependencies
bundle install

# Start the app on port 3000
bundle exec ruby app.rb -p 3000

## ☁️ Deploy to Swisscom Application Cloud
# Push app with a random route
cf push --random-route

## 📁 Create ZIP for Deployment
zip -r ruby_app.zip public views app.rb config.ru Gemfile Gemfile.lock

