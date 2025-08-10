# Railway Deployment Steps

## Step 1: Create Railway Account
1. Go to [railway.app](https://railway.app/)
2. Click "Login" or "Start a New Project"
3. Sign up with GitHub (recommended)

## Step 2: Deploy Your Backend
1. Click "Deploy from GitHub repo"
2. Select your YouTube View Bot repository
3. Railway will automatically:
   - Detect it's a Node.js project
   - Use the `railway.json` configuration I created
   - Install dependencies with `npm install`
   - Start with `node server.js`

## Step 3: Get Your Live URL
1. After deployment (takes 2-3 minutes), you'll see your app URL
2. It will look like: `https://[project-name]-production.up.railway.app`
3. Test it by visiting: `[your-url]/health`

## Step 4: Update Frontend
1. Copy your Railway URL
2. Update the frontend with the new backend URL
3. Redeploy frontend to Netlify

Your ultra-maximum bot will then be fully live!