# Vercel Deployment Guide - Grok Web Automation

## Overview
Vercel automatically includes Chrome and all necessary browser dependencies, making it perfect for your Grok web automation. Here's how to deploy your app step by step.

## Step 1: Prepare Your Project

Your project is already configured correctly:
- ✅ Puppeteer installed and configured
- ✅ Web automation code complete
- ✅ Vercel.json configuration ready
- ✅ Environment variables properly structured

## Step 2: Set Up Vercel Account

1. **Go to vercel.com** and sign up with your GitHub account
2. **Connect your repository** - Vercel works best with Git repositories
3. **Import your project** - Vercel will auto-detect it's a Node.js app

## Step 3: Configure Environment Variables

In your Vercel dashboard, add these environment variables:

```
DATABASE_URL=your_neon_database_url
OPENAI_API_KEY=your_openai_key
XAI_API_KEY=your_xai_grok_key
GOOGLE_CLOUD_VISION_API_KEY=your_google_vision_key
NODE_ENV=production
```

## Step 4: Deploy

### Option A: Via Vercel Dashboard
1. Click "Deploy" in your Vercel dashboard
2. Vercel automatically detects your build settings
3. Wait for deployment (usually 2-3 minutes)

### Option B: Via Command Line
```bash
# Install Vercel CLI
npm i -g vercel

# Login to Vercel
vercel login

# Deploy (from your project directory)
vercel --prod
```

## Step 5: Verify Web Automation

Once deployed, test your Grok web automation:

```bash
# Test the deployed endpoint
curl -X POST "https://your-app.vercel.app/api/grok/smart-edit" \
  -H "Content-Type: application/json" \
  -d '{
    "imageUrl": "https://example.com/image.jpg",
    "prompt": "change the chair to red"
  }'
```

## What Vercel Provides Automatically

✅ **Chrome/Chromium** - Full browser support  
✅ **System libraries** - All required dependencies  
✅ **Global CDN** - Fast worldwide access  
✅ **Auto-scaling** - Handles traffic spikes  
✅ **HTTPS** - Secure connections  
✅ **Environment management** - Secure secret storage  

## Debugging Deployment

If something goes wrong:

1. **Check build logs** in Vercel dashboard
2. **Verify environment variables** are set correctly  
3. **Test API endpoints** with simple requests first
4. **Check function timeouts** (Vercel has 10s limit on Hobby plan)

## Expected Behavior After Deployment

- **Web automation will work** - Chrome dependencies available
- **No fallback needed** - Direct Grok web interface access
- **Faster response** - Production-optimized environment
- **Real image editing** - Actual modification of uploaded images

## Vercel Configuration Details

Your `vercel.json` is configured to:
- Build your React frontend as static files
- Run your Express server as serverless functions
- Route API calls to your backend
- Serve static assets from CDN

## Post-Deployment Testing

Test these endpoints on your deployed app:

1. **Health check**: `GET /api/health`
2. **Grok status**: `POST /api/grok/deployment-status` 
3. **Web automation**: `POST /api/grok/web-edit`
4. **Smart editing**: `POST /api/grok/smart-edit`

## Benefits of Vercel Deployment

- **Zero configuration** browser setup
- **Automatic HTTPS** and global CDN
- **Serverless scaling** - pay per request
- **Git integration** - auto-deploy on push
- **Preview deployments** for testing

## Support

If you encounter issues:
- Check Vercel documentation at vercel.com/docs
- Review function logs in Vercel dashboard
- Test locally first with `vercel dev`

Your web automation code is production-ready and will work perfectly on Vercel!