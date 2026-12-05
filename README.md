# HouseLearning Docs

Welcome to the documentation site for **HouseLearning**. It contains installation guidance, help articles, developer guides, and a reference for the Firebase HTTPS functions currently documented by the project. HouseLearning does not currently expose a general public REST API.

This repo gives you:

- 🔥 A clean docs UI  
- 📘 Developer guides that actually make sense  
- ⚙️ Config pages so you don’t get lost  
- 💾 API references & data models  
- 💾 Firebase function reference, data models, and an OpenAPI 3.1 specification  
- 🛠 Troubleshooting that slaps  
- 📡 Built-in feedback + cookie banners  
- 📚 A simple, extensible file structure  

Clone the repository and preview the docs locally:
```sh
git clone https://github.com/houselearning/docs.git
cd docs
```

Then run:
```
npx serve .
```
Alternatively, open the folder with VS Code Live Server.

## 📁 Project Structure
```
/docs
  /api
    dev-guides.html
    models.html
    openapi.json
    reference.html
    status.html
  /helpcenter
  /installation
  /intro
  /markdown
  /readthedocs
  /roadmap
  /web-img-assets
  forum.html
  forum-moderation.mjs
  search.js
  docs.json
  index.html
  404.html
```

## 📦 Features

### ✨ Modern Docs UI  
- Rounded corners, smooth shadows  
- Mobile-responsive  
- Light, clean, readable layout  

### 🔍 Search System  
Powered by a docs.json index:
- Instant results  
- Title/description matching  
- Clean dropdown UI  

### 🧩 Developer-Focused Content  
- Current Firebase HTTPS function contracts and data models  
- An OpenAPI 3.1 specification for those documented functions  
- Developer guides  
- Patterns + best practices  

### 🛠 Troubleshooting  
Quick fixes, error explanations, and “Still Stuck?” links baked into the flow.

## 📡 Shared Runtime

Pages may load shared search, cookie-consent, and feedback assets from the configured HouseLearning deployment paths. When previewing locally, use a server and account for those deployment-root URLs.
## 🤝 Contributing

Pull requests? Yes.  
Just fork → edit → PR.


## 📜 License

Apache Licence 2.0.

## 💬 Final Note

The documentation changes alongside the project. Please report broken links, outdated behavior, or missing endpoint details through the repository issue tracker.
