**This project is archived.** For up-to-date DocuSeal API and Embedding demo apps, see:

| Demo app | Tech stack |
|---|---|
| [docuseal-rails-demo](https://github.com/docusealco/docuseal-rails-demo) | Rails |
| [docuseal-django-demo](https://github.com/docusealco/docuseal-django-demo) | Django |
| [docuseal-laravel-demo](https://github.com/docusealco/docuseal-laravel-demo) | Laravel |
| [docuseal-nextjs-demo](https://github.com/docusealco/docuseal-nextjs-demo) | Next.js |
| [docuseal-nodejs-demo](https://github.com/docusealco/docuseal-nodejs-demo) | Node.js |
| [docuseal-dotnet-demo](https://github.com/docusealco/docuseal-dotnet-demo) | .NET |
| [docuseal-go-demo](https://github.com/docusealco/docuseal-go-demo) | Go |
| [docuseal-java-demo](https://github.com/docusealco/docuseal-java-demo) | Java |

### Setting environment variables

```
cd client && cp .env.sample .env && cd .. && cd server && cp .env.sample .env && cd .. && cp .env.sample .env
```

### Run the client in the development mode

```
cd client && yarn start
```

### Run the server in the development mode

```
cd server && yarn start
```

# Run Docker image locally

docker run --env-file .env -p 3000:3000 docuseal-embed-app
