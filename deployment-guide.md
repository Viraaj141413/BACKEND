# Backend Hosting Options

## Option 1: Railway (Recommended - Free)
1. Go to [Railway.app](https://railway.app/)
2. Sign up with GitHub
3. Click "Deploy from GitHub repo"
4. Select this repository
5. Railway will auto-deploy using `railway.json` config
6. Get your URL: `https://[app-name].railway.app`

## Option 2: Render (Free Tier)
1. Go to [Render.com](https://render.com/)
2. Connect GitHub account
3. Create "New Web Service"
4. Select this repository
5. Use these settings:
   - Build Command: `npm install`
   - Start Command: `node server.js`
6. Get your URL: `https://[app-name].onrender.com`

## Option 3: Fly.io (Free Allowance)
1. Install Fly CLI: `npm install -g @flyio/flyctl`
2. Login: `fly auth login`
3. Deploy: `fly deploy`
4. Uses `fly.toml` configuration
5. Get your URL: `https://[app-name].fly.dev`

## Option 4: Heroku (Paid)
1. Install Heroku CLI
2. `heroku create your-app-name`
3. `git push heroku main`
4. `heroku ps:scale web=1`

## Update Frontend
After deploying, update `client/index.html`:
- Change `API_BASE` to your new backend URL
- Redeploy frontend to Netlify

## Features Supported
- All platforms support Node.js + Express + Socket.IO
- Playwright browser automation
- Real-time WebSocket connections
- CORS enabled for frontend communication