# Deploy Toggl MCP Server to Render

Complete guide for deploying the Toggl MCP Server to Render with Streamable HTTP transport.

## 📋 Prerequisites

1. GitHub account with this repository pushed
2. Render account (free tier available at [render.com](https://render.com))
3. Your Toggl API token (get it from [toggl.com/app/profile](https://toggl.com/app/profile))

## 🚀 Deployment Steps

### Step 1: Create Render Web Service

1. Go to [Render Dashboard](https://dashboard.render.com)
2. Click **New +** → **Web Service**
3. Connect your GitHub repository
4. Configure the service:
   - **Name**: `toggl-mcp-server` (or your preferred name)
   - **Runtime**: Node
   - **Build Command**: `npm install && npm run build`
   - **Start Command**: `node dist/index.js`
   - **Instance Type**: Free

### Step 2: Configure Environment Variables

**No environment variables needed!** The server is stateless and multi-user. Each user provides their own Toggl API token via the `X-Toggl-Token` header.

### Step 3: Deploy

1. Click **Create Web Service**
2. Render will automatically:
   - Clone your repository
   - Install dependencies
   - Build the TypeScript code
   - Start the server
3. Wait for the deployment to complete (usually 2-5 minutes)
4. Note your service URL: `https://your-app-name.onrender.com`

### Step 4: Verify Deployment

Test the health endpoint:

```bash
curl https://your-app-name.onrender.com/health
```

Expected response:
```json
{
  "status": "ok",
  "version": "1.0.0",
  "transport": "streamable-http"
}
```

## 🔧 Configure MCP Clients

### Claude Code Configuration

Add your server using the CLI:

```bash
claude mcp add --transport http toggl https://your-app-name.onrender.com/mcp \
  --header "X-Toggl-Token: YOUR_TOGGL_API_TOKEN"
```

Or add to your configuration file manually:

```json
{
  "mcpServers": {
    "toggl": {
      "type": "http",
      "url": "https://your-app-name.onrender.com/mcp",
      "headers": {
        "X-Toggl-Token": "YOUR_TOGGL_API_TOKEN"
      }
    }
  }
}
```

### Cursor Configuration

Edit `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "toggl": {
      "type": "streamable-http",
      "url": "https://your-app-name.onrender.com/mcp",
      "headers": {
        "X-Toggl-Token": "YOUR_TOGGL_API_TOKEN"
      }
    }
  }
}
```

**Replace `YOUR_TOGGL_API_TOKEN`** with your actual Toggl API token from [toggl.com/app/profile](https://toggl.com/app/profile).

## 🌐 Custom Domain (Optional)

### Option 1: Render Subdomain (Free)

Your app automatically gets: `https://your-app-name.onrender.com`

### Option 2: Custom Domain

1. Go to Render Dashboard → Your Service → **Settings**
2. Scroll to **Custom Domains**
3. Click **Add Custom Domain**
4. Enter your domain (e.g., `toggl.yourdomain.com`)
5. Add a CNAME record in your DNS provider:
   ```
   CNAME  toggl  your-app-name.onrender.com
   ```
6. Wait for DNS propagation (5-30 minutes)
7. Render automatically provisions SSL via Let's Encrypt (free)

## 🔐 Security Features

- **HTTPS Only**: Render enforces HTTPS on all endpoints
- **No Token Storage**: Server never stores user tokens
- **Per-Request Authentication**: Each request validated independently
- **Stateless Architecture**: No session data or cookies
- **Header-Based Auth**: Tokens never appear in URLs or logs

## 📊 Monitoring

### Render Dashboard

1. Go to your service in Render Dashboard
2. View **Logs** tab for real-time server logs
3. Check **Metrics** tab for:
   - Request count
   - Response times
   - Memory usage
   - CPU usage

### Health Checks

Render automatically monitors `/health` endpoint:
- Checks every 30 seconds
- Auto-restarts if unhealthy
- Free tier has some cold start delays

## 🐛 Troubleshooting

### 1. "Service Unavailable" or "Not Found"

**Problem**: Render free tier spins down after 15 minutes of inactivity

**Solution**:
- First request after inactivity takes 30-60 seconds (cold start)
- Consider upgrading to paid tier for 24/7 uptime
- Or use a service like [UptimeRobot](https://uptimerobot.com) to ping health endpoint

### 2. "Missing X-Toggl-Token header"

**Problem**: Token not configured in MCP client

**Solution**:
- Verify `headers` field in your MCP configuration
- Check token format: `"X-Toggl-Token": "your_token_here"`
- Ensure no extra spaces or quotes in token value

### 3. "API Error: 401 Unauthorized"

**Problem**: Invalid or expired Toggl API token

**Solution**:
- Generate new token at [toggl.com/app/profile](https://toggl.com/app/profile)
- Update token in your MCP client configuration
- Verify token has correct permissions

### 4. Build Fails on Render

**Problem**: Dependencies or TypeScript compilation errors

**Solution**:
- Check Render logs for specific errors
- Verify `package.json` has correct SDK version (^1.10.0)
- Ensure all dependencies are listed
- Try building locally first: `npm install && npm run build`

### 5. MCP Client Can't Connect

**Problem**: Client configuration or network issues

**Solution**:
- Test health endpoint first: `curl https://your-app.onrender.com/health`
- Verify URL in client config matches Render URL exactly
- Check for typos in `type` field (`streamable-http` not `http-streamable`)
- Restart your MCP client after config changes

## 🔄 Updates and Redeployment

### Automatic Deployment

Render auto-deploys on every push to your connected branch:

```bash
git add .
git commit -m "Update feature"
git push origin main
```

Render will:
1. Detect the push
2. Rebuild the service
3. Deploy with zero downtime (paid tier) or brief downtime (free tier)

### Manual Deployment

1. Go to Render Dashboard → Your Service
2. Click **Manual Deploy** → **Deploy latest commit**

## 💰 Costs

### Free Tier
- ✅ 750 hours/month (enough for 24/7 operation)
- ✅ Auto-sleep after 15 minutes of inactivity
- ✅ SSL certificates included
- ✅ Custom domains supported
- ⚠️ Slower cold starts (~30-60 seconds)
- ⚠️ Shared resources

### Paid Tier ($7/month)
- ✅ No auto-sleep (instant responses)
- ✅ Zero-downtime deployments
- ✅ Dedicated resources
- ✅ Better performance

## 📚 Additional Resources

- [Render Documentation](https://render.com/docs)
- [MCP Specification](https://modelcontextprotocol.io)
- [Toggl API Documentation](https://developers.track.toggl.com)

## 🆘 Need Help?

- Check the [GitHub Issues](https://github.com/your-repo/issues)
- Review server logs in Render Dashboard
- Test locally first: `npm run dev` (opens on port 3000)

---

**Quick Start Summary:**
1. Push to GitHub
2. Create Render Web Service
3. Deploy (automatic)
4. Get URL from Render
5. Configure MCP client with URL + your Toggl token
6. Start tracking time! 🎉
