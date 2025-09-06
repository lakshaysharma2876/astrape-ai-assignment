# Environment Variables for Vercel Deployment

## Frontend (.env file in root directory)
```
VITE_API_URL=https://your-backend-app.vercel.app/api
```

## Backend Environment Variables (Set in Vercel Dashboard)
```
FRONTEND_URL=https://your-frontend-app.vercel.app
JWT_SECRET=your-secure-jwt-secret-key-here
NODE_ENV=production
```

## Important Notes for Vercel Deployment:

### 1. Database Limitation
- **Issue**: Vercel uses serverless functions that don't persist data
- **Current Solution**: Using in-memory SQLite database (data resets on each deployment)
- **Better Solution**: Use a cloud database like:
  - PlanetScale (MySQL)
  - Supabase (PostgreSQL)
  - MongoDB Atlas
  - Firebase Firestore

### 2. Deployment Steps:
1. Deploy backend first to get the API URL
2. Set environment variables in Vercel dashboard
3. Deploy frontend with the backend URL
4. Test the connection

### 3. Vercel Configuration:
- `vercel.json` file is already configured
- Backend entry point: `server/server.js`
- API routes: `/api/*` → `server/server.js`

### 4. Testing:
- Backend health: `https://your-backend.vercel.app/api/products`
- Frontend should connect to: `https://your-backend.vercel.app/api`
