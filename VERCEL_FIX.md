# Quick Fix: "Scan failed. Please try again." Error

## Problem
The deployed frontend on Vercel is showing the error: **"Scan failed. Please try again."**

## Root Cause
The environment variable `NEXT_PUBLIC_API_URL` is **not configured in Vercel**, causing the frontend to fail when trying to connect to the backend.

## Solution

### Step 1: Add Environment Variable in Vercel

1. Go to [Vercel Dashboard](https://vercel.com/dashboard)
2. Select your `privacyscan-frontend` project
3. Click on **Settings** tab
4. Click on **Environment Variables** in the left sidebar
5. Add a new environment variable:
   - **Key:** `NEXT_PUBLIC_API_URL`
   - **Value:** `https://privacyscan-backend.onrender.com`
   - **Environments:** ✅ Production, ✅ Preview, ✅ Development
6. Click **Save**

### Step 2: Redeploy the Application

1. Go to **Deployments** tab
2. Find the latest deployment
3. Click the **three dots** (...) menu
4. Select **Redeploy**
5. Click **Redeploy** to confirm

### Step 3: Wait for Deployment

- Redeployment usually takes 1-2 minutes
- Once complete, you'll see "Deployment Ready"

### Step 4: Test the Application

1. Visit your site: `https://privacyscan-frontend.vercel.app`
2. Fill in the scan form
3. Click "Start Privacy Scan"
4. ⚠️ **First request may take 30-60 seconds** (Render free tier wakes up from sleep)
5. You should now see scan results instead of an error!

## Visual Guide

### Where to Add Environment Variable

```
Vercel Dashboard
├── Your Project (privacyscan-frontend)
│   ├── Settings
│   │   ├── Environment Variables  ← Click here
│   │   │   ├── Key: NEXT_PUBLIC_API_URL
│   │   │   ├── Value: https://privacyscan-backend.onrender.com
│   │   │   └── Environments: Production, Preview, Development
```

## Verification

After redeployment, you can verify the environment variable is working:

1. Open the deployed site
2. Open browser DevTools (F12)
3. Go to **Console** tab
4. When you submit the form, check the **Network** tab
5. Look for the `scan/start` request
6. The URL should be: `https://privacyscan-backend.onrender.com/scan/start`

## Expected Behavior

- ✅ Form submission shows loading state
- ✅ First request might take 30-60 seconds (backend waking up)
- ✅ Scan results appear with broker information
- ✅ DSAR letter generation links work

## Still Having Issues?

If you're still seeing errors:

1. **Clear browser cache** and try again
2. **Check browser console** for specific error messages
3. **Test backend directly**: Visit https://privacyscan-backend.onrender.com/health
   - Should return: `{"status":"ok"}`
4. **Check Vercel logs**: Go to Deployments → Click on deployment → View Function Logs
5. **Verify environment variable**: Settings → Environment Variables → Confirm it's there

## Need More Help?

See the full [DEPLOYMENT.md](./DEPLOYMENT.md) guide for comprehensive deployment instructions and troubleshooting.
