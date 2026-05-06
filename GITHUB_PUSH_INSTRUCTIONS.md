# Lab 4 - Online Store Angular Application

## Project Location
`~/Desktop/webdev/lab4/online-store`

## Project Status
✅ **COMPLETED AND READY TO PUSH**

The project has been successfully created and built locally. All files are committed to Git.

## To Push to GitHub

1. Create a new repository on GitHub (https://github.com/new)
   - Repository name: `lab4-online-store` (or your preferred name)
   - Do NOT initialize with README, .gitignore, or license

2. In the project directory, add the remote and push:
```bash
cd ~/Desktop/webdev/lab4/online-store

git remote add origin https://github.com/YOUR_USERNAME/lab4-online-store.git
git branch -M main
git push -u origin main
```

Replace `YOUR_USERNAME` with your actual GitHub username.

## Project Structure

```
online-store/
├── src/
│   ├── app/
│   │   ├── components/
│   │   ├── product-card/
│   │   │   │   └── product-card.component.ts
│   │   │   └── product-list/
│   │   │       └── product-list.component.ts
│   │   ├── models/
│   │   │   ├── product.model.ts
│   │   │   └── products.data.ts
│   │   ├── services/
│   │   │   └── product.service.ts
│   │   ├── app.ts
│   │   ├── app.config.ts
│   │   └── app.routes.ts
│   ├── main.ts
│   ├── index.html
│   └── styles.css
├── public/
│   └── favicon.ico
├── angular.json
├── package.json
├── tsconfig.json
├── README.md
└── .gitignore
```

## Features Implemented

✅ Angular 17+ with standalone components
✅ 10 real products from Kaspi.kz
✅ Responsive product grid (desktop, tablet, mobile)
✅ Product image gallery with thumbnails
✅ Star rating display
✅ WhatsApp and Telegram share functionality
✅ Direct links to Kaspi.kz
✅ Clean, modern UI with animations
✅ No comments in code (as required)
✅ TypeScript with strong typing
✅ CSS Grid and Flexbox layout

## Running Locally

```bash
cd ~/Desktop/webdev/lab4/online-store
npm install
ng serve
```

Then open http://localhost:4200 in your browser.
## Build for Production

```bash
npm run build
```

Output will be in `dist/online-store/`

## Git Status

Current commit: `90c582f - Initial commit: Lab 4 Online Store Angular application`

All files are staged and committed. Ready to push to GitHub.
