# PrivacyScan Frontend - Deployment Guide

## Vercel Deployment

### Prerequisites
- GitHub repository with the code
- Vercel account connected to GitHub

### Environment Variables Configuration

**CRITICAL:** The frontend requires the following environment variable to be set in Vercel:

| Variable Name | Value | Description |
|--------------|-------|-------------|
| `NEXT_PUBLIC_API_URL` | `https://privacyscan-backend.onrender.com` | Backend API URL |

### How to Set Environment Variables in Vercel

1. Go to your project in Vercel dashboard
2. Navigate to **Settings** → **Environment Variables**
3. Add the following variable:
   - **Key:** `NEXT_PUBLIC_API_URL`
   - **Value:** `https://privacyscan-backend.onrender.com`
   - **Environments:** Select all (Production, Preview, Development)
4. Click **Save**
5. **Redeploy** your application:
   - Go to **Deployments** tab
   - Click on the three dots (...) next to the latest deployment
   - Select **Redeploy**
   - Check "Use existing Build Cache" (optional for faster deployment)
   - Click **Redeploy**

### Verification

After redeployment, verify the environment variable is working:

1. Visit your deployed site
2. Open browser console (F12)
3. Type: `process.env.NEXT_PUBLIC_API_URL` or check the Network tab when submitting the form
4. It should show: `https://privacyscan-backend.onrender.com`

### Common Issues

#### Issue 1: "Scan failed. Please try again." error
**Cause:** Environment variable `NEXT_PUBLIC_API_URL` is not set in Vercel or is set incorrectly.

**Solution:** 
- Verify the environment variable is set in Vercel dashboard
- Make sure you redeployed after adding the variable
- Check that there are no typos in the URL

#### Issue 2: Backend takes too long to respond
**Cause:** Render free tier spins down services after inactivity. First request after spin-down can take 30-60 seconds.

**Solution:** 
- This is expected behavior on Render free tier
- The frontend should show a loading state
- Subsequent requests will be fast
- Consider upgrading to Render paid tier for production use

#### Issue 3: CORS errors in browser console
**Cause:** Backend CORS configuration doesn't allow frontend domain.

**Solution:** 
- Backend is already configured to allow all origins (`*`)
- If you want to restrict to specific origins, update the backend CORS settings

### Local Development

For local development, create a `.env.local` file:

```bash
NEXT_PUBLIC_API_URL=http://localhost:5000
```

This file is automatically ignored by git (already in `.gitignore`).

### Production Checklist

Before going to production:

- [ ] Set `NEXT_PUBLIC_API_URL` in Vercel environment variables
- [ ] Redeploy the frontend after setting environment variables
- [ ] Test the scan functionality with real data
- [ ] Verify DSAR letter generation works
- [ ] Check that all links open correctly
- [ ] Test on different devices and browsers
- [ ] Monitor Render backend for cold start times
- [ ] Consider upgrading Render to prevent cold starts in production

### Troubleshooting

If you encounter issues:

1. Check browser console for error messages
2. Check Vercel deployment logs
3. Check Render backend logs
4. Verify environment variables are set correctly
5. Test backend endpoints directly using curl or Postman
6. Clear browser cache and try again

### Support

For issues related to:
- **Vercel deployment:** Check Vercel documentation or support
- **Render backend:** Check Render documentation or support
- **Application bugs:** Create an issue in the GitHub repository
