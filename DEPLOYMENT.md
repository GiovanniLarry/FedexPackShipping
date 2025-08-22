# FedPackTrack Deployment Guide

## Deploying to Railway

### Prerequisites
- GitHub account with your FedPackTrack repository
- Railway account (sign up at [railway.app](https://railway.app))

### Step 1: Prepare Your Repository
1. Ensure your code is pushed to GitHub
2. Make sure all dependencies are in `package.json`
3. Verify the build script works locally: `npm run build`

### Step 2: Deploy to Railway
1. **Sign up/Login** to Railway at [railway.app](https://railway.app)
2. **Create New Project** → "Deploy from GitHub repo"
3. **Select your repository** (FedPackTrack)
4. **Add PostgreSQL Database**:
   - Click "New" → "Database" → "PostgreSQL"
   - Railway will automatically create a PostgreSQL database

### Step 3: Configure Environment Variables
In your Railway project dashboard, go to "Variables" and add:

```
DATABASE_URL=postgresql://[Railway will provide this automatically]
NODE_ENV=production
PORT=3000
HOST=0.0.0.0
SESSION_SECRET=your-random-secret-string-here
```

### Step 4: Deploy
1. Railway will automatically detect your Node.js app
2. It will run `npm install` and `npm run build`
3. Then start your app with `npm start`
4. Your app will be available at the provided Railway URL

### Step 5: Set Up Database
1. Go to your PostgreSQL database in Railway
2. Copy the connection string
3. Set it as `DATABASE_URL` in your environment variables
4. Run database migrations (Railway will handle this automatically)

### Step 6: Connect Your Domain
1. In Railway dashboard, go to "Settings" → "Domains"
2. Add your custom domain
3. Update your DNS settings to point to Railway's servers

## Environment Variables Explained

- **DATABASE_URL**: PostgreSQL connection string (provided by Railway)
- **NODE_ENV**: Set to "production" for optimized builds
- **PORT**: Railway will set this automatically
- **HOST**: Set to "0.0.0.0" to accept all connections
- **SESSION_SECRET**: Random string for session encryption

## Troubleshooting

### Build Issues
- Check Railway logs for build errors
- Ensure all dependencies are in `package.json`
- Verify TypeScript compilation works locally

### Database Issues
- Ensure `DATABASE_URL` is correctly set
- Check database connection in Railway logs
- Run `npm run db:push` if migrations fail

### Runtime Issues
- Check application logs in Railway dashboard
- Verify environment variables are set correctly
- Ensure port configuration is correct

## Cost Estimation
- **Railway**: $5-10/month (includes database)
- **Domain**: $10-15/year (if purchased separately)

## Support
If you encounter issues:
1. Check Railway documentation
2. Review application logs
3. Verify environment variables
4. Test locally with production settings
