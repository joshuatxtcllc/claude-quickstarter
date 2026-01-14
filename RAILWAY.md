# Railway Deployment Guide

This guide explains how to deploy Claude Quickstarts on [Railway](https://railway.app), a modern platform for deploying applications with minimal configuration.

## Overview

This repository is configured as a Railway-ready fork, allowing you to deploy any of the quickstart applications independently. Each application has its own Railway configuration files (`railway.toml` and `railway.json`).

## Recommended Applications for Railway

### ✅ Best for Railway

These applications work excellently on Railway with minimal configuration:

#### 1. **Customer Support Agent**
- **Path**: `customer-support-agent/`
- **Type**: Next.js Application
- **Port**: 3000 (auto-detected)
- **Requirements**: Anthropic API Key, AWS Credentials (for Bedrock)

#### 2. **Financial Data Analyst**
- **Path**: `financial-data-analyst/`
- **Type**: Next.js Application
- **Port**: 3000 (auto-detected)
- **Requirements**: Anthropic API Key

### ⚠️ Limited Functionality on Railway

These applications can be deployed but with limitations:

#### 3. **Computer Use Demo**
- **Path**: `computer-use-demo/`
- **Type**: Docker with VNC/GUI
- **Limitations**: VNC and desktop features may not work on Railway due to multiple port requirements
- **Recommended**: Deploy locally or on a platform that supports multiple exposed ports

#### 4. **Browser Use Demo**
- **Path**: `browser-use-demo/`
- **Type**: Docker with VNC/GUI
- **Limitations**: Similar to Computer Use Demo
- **Recommended**: Deploy locally or on a platform that supports multiple exposed ports

## Deployment Instructions

### Prerequisites

1. A [Railway account](https://railway.app) (free tier available)
2. Railway CLI installed (optional but recommended):
   ```bash
   npm install -g @railway/cli
   ```
3. Your Anthropic API key from [console.anthropic.com](https://console.anthropic.com)

### Method 1: Deploy via Railway Dashboard (Recommended)

1. **Fork this repository** (if you haven't already):
   - This repository is already a fork configured for Railway deployment
   - You can make changes without affecting the original repository

2. **Create a new project on Railway**:
   - Go to [Railway Dashboard](https://railway.app/dashboard)
   - Click "New Project"
   - Select "Deploy from GitHub repo"
   - Choose this repository (`joshuatxtcllc/claude-quickstarter`)

3. **Configure the service**:
   - Railway will detect this is a monorepo
   - Set the **Root Directory** to the specific quickstart you want to deploy:
     - For Customer Support Agent: `customer-support-agent`
     - For Financial Data Analyst: `financial-data-analyst`
     - For Computer Use Demo: `computer-use-demo`
     - For Browser Use Demo: `browser-use-demo`

4. **Add environment variables**:
   - Go to the "Variables" tab in your Railway service
   - Add the required environment variables (see below)

5. **Deploy**:
   - Railway will automatically build and deploy your application
   - You'll get a public URL once deployment is complete

### Method 2: Deploy via Railway CLI

1. **Login to Railway**:
   ```bash
   railway login
   ```

2. **Navigate to the quickstart directory**:
   ```bash
   cd customer-support-agent  # or financial-data-analyst, etc.
   ```

3. **Initialize Railway project**:
   ```bash
   railway init
   ```

4. **Add environment variables**:
   ```bash
   railway variables set ANTHROPIC_API_KEY=your_api_key_here
   # Add other required variables
   ```

5. **Deploy**:
   ```bash
   railway up
   ```

## Environment Variables

### Customer Support Agent

Required variables:
```bash
ANTHROPIC_API_KEY=your_anthropic_api_key
BAWS_ACCESS_KEY_ID=your_aws_access_key_id
BAWS_SECRET_ACCESS_KEY=your_aws_secret_access_key
```

Optional variables:
```bash
NEXT_PUBLIC_INCLUDE_LEFT_SIDEBAR=true
NEXT_PUBLIC_INCLUDE_RIGHT_SIDEBAR=true
```

> **Note**: The AWS variables use a `B` prefix to avoid conflicts with Railway's built-in AWS variables.

### Financial Data Analyst

Required variables:
```bash
ANTHROPIC_API_KEY=your_anthropic_api_key
```

### Computer Use Demo

Required variables:
```bash
ANTHROPIC_API_KEY=your_anthropic_api_key
```

Optional variables:
```bash
WIDTH=1024
HEIGHT=768
```

### Browser Use Demo

Required variables:
```bash
ANTHROPIC_API_KEY=your_anthropic_api_key
```

Optional variables:
```bash
VNC_PORT=5900
STREAMLIT_PORT=8501
NOVNC_PORT=6080
HTTP_PORT=8080
```

## Configuration Files

Each quickstart includes the following Railway configuration files:

- **`railway.toml`**: Primary configuration file (TOML format)
- **`railway.json`**: Alternative configuration file (JSON format)
- **`.env.example`**: Template for environment variables

Railway will automatically detect and use these configuration files during deployment.

## Monorepo Structure

This repository is structured as a monorepo with multiple independent applications. When deploying to Railway:

1. **Each application is deployed separately** - Railway treats each subdirectory as its own service
2. **Set the correct Root Directory** - Make sure to specify which quickstart you want to deploy
3. **Independent configurations** - Each app has its own `railway.toml` and dependencies

## Troubleshooting

### Build Failures

If your build fails:

1. Check that the Root Directory is set correctly
2. Verify all required environment variables are set
3. Check the build logs in Railway dashboard for specific errors

### Next.js Applications Not Starting

For Next.js apps (Customer Support, Financial Data Analyst):

1. Ensure `NODE_ENV=production` is set
2. Verify the start command is `npm start` (not `npm run dev`)
3. Check that `npm run build` completes successfully

### Docker Applications Issues

For Docker-based apps (Computer Use, Browser Use):

1. These apps require significant resources - ensure your Railway plan supports them
2. VNC/GUI features may not work due to Railway's port limitations
3. Consider deploying these locally or on a different platform

## Continuous Deployment

Railway automatically deploys when you push to your repository:

1. **Make changes** to your fork
2. **Commit and push** to GitHub:
   ```bash
   git add .
   git commit -m "Your changes"
   git push origin claude/railway-deployment-fork-5VWuY
   ```
3. **Railway auto-deploys** - Your changes will be automatically deployed

## Cost Considerations

- **Hobby Plan**: Free tier with $5/month credit (suitable for testing)
- **Pro Plan**: $20/month with additional resources
- **Next.js apps**: Typically use minimal resources
- **Docker apps**: May require more resources due to containerization

## Additional Resources

- [Railway Documentation](https://docs.railway.app)
- [Railway Discord Community](https://discord.gg/railway)
- [Anthropic API Documentation](https://docs.claude.com)
- [Claude Quickstarts Repository](https://github.com/anthropics/anthropic-quickstarts)

## Support

For issues with:
- **Railway deployment**: Check [Railway Docs](https://docs.railway.app) or [Railway Discord](https://discord.gg/railway)
- **Claude API**: Check [Anthropic Support](https://support.anthropic.com)
- **This fork**: Open an issue on your GitHub repository

## Making Changes to Your Fork

Since this is your dedicated fork, you can:

1. Modify any quickstart application
2. Add new features or configurations
3. Customize for your specific needs
4. All changes are isolated from the original repository

Remember to commit and push changes to keep your Railway deployments in sync!
