# Social Media Platform

A mini social media platform built with Express.js, MongoDB, and modern web technologies.

## Features

### Core Features
- ✅ **User Authentication** (Register/Login/Logout) with JWT
- ✅ **User Profiles** with bio and profile pictures
- ✅ **Create Posts** with text and image support
- ✅ **Comment on Posts** with nested replies
- ✅ **Like Posts** with real-time updates
- ✅ **Follow/Unfollow Users** system
- ✅ **News Feed** showing posts from followed users
- ✅ **Search Users** functionality

### Bonus Features
- ✅ **Image Upload** for profile pictures and posts
- ✅ **Edit Profile** functionality
- ✅ **Delete Posts** (author only)
- ✅ **Responsive Design** for mobile and desktop
- ✅ **Modern UI** with smooth animations
- ✅ **Toast Notifications** for user feedback
- ✅ **Pagination** for posts and comments
- ✅ **Real-time Updates** without page refresh

## Tech Stack

### Backend
- **Node.js** with Express.js
- **MongoDB** with Mongoose ODM
- **JWT** for authentication
- **bcryptjs** for password hashing
- **multer** for file uploads
- **express-validator** for input validation

### Frontend
- **HTML5** with semantic markup
- **CSS3** with modern features (Grid, Flexbox, Variables)
- **Vanilla JavaScript** (ES6+)
- **Font Awesome** for icons
- **Responsive Design** with mobile-first approach

## Project Structure

```
social-media-platform/
├── models/                 # Database models
│   ├── User.js            # User model with auth and follow system
│   ├── Post.js            # Post model with likes and comments
│   └── Comment.js         # Comment model with nested replies
├── routes/                # API routes
│   ├── auth.js            # Authentication routes
│   ├── users.js           # User management routes
│   ├── posts.js           # Post management routes
│   ├── comments.js        # Comment management routes
│   └── upload.js          # File upload routes
├── middleware/             # Custom middleware
│   └── auth.js            # JWT authentication middleware
├── public/                # Frontend assets
│   ├── index.html         # Main HTML file
│   ├── styles.css         # CSS styles
│   └── script.js          # JavaScript functionality
├── uploads/               # Uploaded images directory
├── .env                   # Environment variables
├── server.js              # Main server file
├── package.json           # Dependencies and scripts
└── README.md              # This file
```

## Installation and Setup

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or cloud instance)
- Git

### 1. Clone the Repository
```bash
git clone <repository-url>
cd social-media-platform
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Environment Setup
Create a `.env` file in the root directory:
```env
PORT=5000
MONGODB_URI=mongodb://localhost:27017/social_media
JWT_SECRET=your_jwt_secret_key_here_change_in_production
JWT_EXPIRE=7d
```

### 4. Start MongoDB
Make sure MongoDB is running on your system:
```bash
# For local MongoDB
mongod

# Or use MongoDB Atlas for cloud database
```

### 5. Start the Server
```bash
# Development mode with auto-restart
npm run dev

# Production mode
npm start
```

The application will be available at `http://localhost:5000`

## API Endpoints

### Authentication
- `POST /api/auth/register` - Register new user
- `POST /api/auth/login` - Login user
- `GET /api/auth/me` - Get current user info

### Users
- `GET /api/users/:userId` - Get user profile
- `PUT /api/users/profile` - Update user profile
- `POST /api/users/follow/:userId` - Follow/unfollow user
- `GET /api/users/search/:query` - Search users
- `GET /api/users/:userId/followers` - Get user's followers
- `GET /api/users/:userId/following` - Get user's following

### Posts
- `POST /api/posts` - Create new post
- `GET /api/posts/feed` - Get news feed
- `GET /api/posts/:postId` - Get single post
- `POST /api/posts/:postId/like` - Like/unlike post
- `DELETE /api/posts/:postId` - Delete post
- `GET /api/posts/user/:userId` - Get user's posts

### Comments
- `POST /api/comments` - Create comment
- `GET /api/comments/post/:postId` - Get post comments
- `DELETE /api/comments/:commentId` - Delete comment
- `GET /api/comments/:commentId/replies` - Get comment replies

### Upload
- `POST /api/upload/profile-picture` - Upload profile picture
- `POST /api/upload/post-image` - Upload post image

## Database Schema

### User Model
```javascript
{
  username: String (required, unique, 3-30 chars)
  email: String (required, unique, valid email)
  password: String (required, hashed)
  bio: String (optional, max 500 chars)
  profilePicture: String (optional)
  followers: [ObjectId] (ref: User)
  following: [ObjectId] (ref: User)
  createdAt: Date
}
```

### Post Model
```javascript
{
  author: ObjectId (required, ref: User)
  content: String (required, max 2000 chars)
  image: String (optional)
  likes: [ObjectId] (ref: User)
  comments: [ObjectId] (ref: Comment)
  createdAt: Date
}
```

### Comment Model
```javascript
{
  post: ObjectId (required, ref: Post)
  author: ObjectId (required, ref: User)
  text: String (required, max 1000 chars)
  parentComment: ObjectId (optional, ref: Comment)
  replies: [ObjectId] (ref: Comment)
  createdAt: Date
}
```

## Features Implementation

### Authentication System
- JWT-based authentication with secure password hashing
- Protected routes with middleware
- Token-based session management
- Automatic logout on token expiration

### Feed Algorithm
- Posts from followed users + own posts
- Sorted by most recent first
- Pagination support for large datasets
- Real-time updates without page refresh

### Like System
- Toggle like/unlike functionality
- Real-time like count updates
- Visual feedback with heart icon animation

### Follow System
- Many-to-many relationship between users
- Follow/unfollow with single API call
- Follower/following counts
- Feed updates based on following relationships

### Image Upload
- Secure file upload with multer
- Image validation (type and size)
- Automatic file naming with timestamps
- Static file serving

## Security Features

- Password hashing with bcryptjs
- JWT token authentication
- Input validation and sanitization
- File upload security (type/size limits)
- CORS configuration
- Environment variable protection

## Performance Optimizations

- Database indexing for common queries
- Pagination for large datasets
- Efficient population of related data
- Optimized image serving
- Minimal DOM manipulation

## Browser Support

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests if applicable
5. Submit a pull request

## Future Enhancements

- [ ] Real-time notifications
- [ ] Direct messaging system
- [ ] Stories feature
- [ ] Hashtag support
- [ ] Post analytics
- [ ] Dark mode toggle
- [ ] Mobile app (React Native)
- [ ] WebSocket integration for real-time updates

## License

This project is licensed under the ISC License.

## Deployment

### Heroku Deployment
```bash
# Install Heroku CLI
heroku create
heroku config:set MONGODB_URI=your_mongodb_uri
heroku config:set JWT_SECRET=your_jwt_secret
git push heroku main
```

### Docker Deployment
```dockerfile
FROM node:16-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
EXPOSE 5000
CMD ["npm", "start"]
```

## Support

For issues and questions, please open an issue on the GitHub repository.

---

**Built with ❤️ using modern web technologies**
