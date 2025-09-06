# Deployment Guide

## Environment Variables Setup

### For Frontend (Vite)
Create a `.env` file in the root directory with:
```
VITE_API_URL=https://your-backend-domain.com/api
```

### For Backend (Node.js)
Create a `.env` file in the `server/` directory with:
```
PORT=3001
JWT_SECRET=your-secure-jwt-secret-key
DATABASE_PATH=./ecommerce.db
FRONTEND_URL=https://your-frontend-domain.com
```

## Common Deployment Issues & Solutions

### 1. Products Not Loading
- **Issue**: Frontend can't connect to backend API
- **Solution**: Set `VITE_API_URL` environment variable to your backend URL
- **Check**: Visit `https://your-backend-domain.com/api/health` to verify backend is running

### 2. CORS Errors
- **Issue**: Browser blocks requests due to CORS policy
- **Solution**: Set `FRONTEND_URL` environment variable in backend
- **Check**: Ensure frontend URL matches exactly (including https/http)

### 3. Database Issues
- **Issue**: Database file not found or permissions error
- **Solution**: Set `DATABASE_PATH` to absolute path in production
- **Check**: Ensure database file exists and has proper permissions

### 4. Authentication Issues
- **Issue**: JWT tokens not working
- **Solution**: Set a secure `JWT_SECRET` environment variable
- **Check**: Use a strong, random secret key

## Testing Your Deployment

1. **Backend Health Check**: `GET /api/health`
2. **Products Endpoint**: `GET /api/products`
3. **Categories Endpoint**: `GET /api/categories`

## Production Checklist

- [ ] Set all environment variables
- [ ] Use HTTPS in production
- [ ] Set secure JWT secret
- [ ] Configure proper CORS origins
- [ ] Set up database backups
- [ ] Monitor server logs for errors
- [ ] Test all API endpoints
- [ ] Verify frontend can connect to backend
