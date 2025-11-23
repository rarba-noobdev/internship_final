# levǝl - E-Commerce Platform

A full-stack e-commerce application built with Next.js 14, featuring a modern UI, seller dashboard, and comprehensive order management system.

## Features

### Customer Features
- Product browsing with filtering and search capabilities
- Shopping cart with real-time updates
- Order placement and tracking
- Secure user authentication
- Responsive design for all devices
- Optimized image loading

### Seller Features
- Dedicated seller dashboard
- Product management (create, update, delete)
- Order processing and management
- Role-based access control

### Technical Features
- Server-side rendering for optimal performance
- RESTful API with Next.js Route Handlers
- MongoDB database integration with Mongoose
- Real-time UI updates
- Comprehensive error handling
- Multi-CDN image support

## Technology Stack

**Frontend**
- Next.js 14 (App Router)
- React 18
- TailwindCSS
- Shadcn/ui Components
- Lucide React Icons

**Backend**
- Next.js API Routes
- MongoDB with Mongoose ODM
- Clerk Authentication
- Inngest for event processing

**Infrastructure**
- Cloudinary for image hosting
- Support for Amazon S3 and other CDNs

## Prerequisites

- Node.js 18 or higher
- MongoDB database (local or MongoDB Atlas)
- Clerk account for authentication
- Cloudinary account (optional, for image uploads)

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/rarba-noobdev/clg_internshipa.git
cd clg_internshipa
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Environment Configuration

Create a `.env.local` file in the root directory with the following variables:

```env
# Database
MONGODB_URI=your_mongodb_connection_string

# Authentication (Clerk)
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/

# Application Settings
NEXT_PUBLIC_CURRENCY=₹

# Image Hosting (Cloudinary - Optional)
NEXT_PUBLIC_CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret

# Event Processing (Inngest - Optional)
INNGEST_EVENT_KEY=your_inngest_key
INNGEST_SIGNING_KEY=your_signing_key
```

### 4. Configure Image Domains

Update `next.config.js` to include your image hosting domains:

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
    images: {
        remotePatterns: [
            {
                protocol: 'https',
                hostname: 'res.cloudinary.com',
                pathname: '**',
            },
            {
                protocol: 'https',
                hostname: 'm.media-amazon.com',
                pathname: '/images/**',
            },
            {
                protocol: 'https',
                hostname: 'in.static.webuy.com',
                pathname: '**',
            },
            {
                protocol: 'https',
                hostname: 'img.clerk.com',
                pathname: '**',
            },
        ],
    },
};

export default nextConfig;
```

### 5. Run Development Server

```bash
npm run dev
```

The application will be available at `http://localhost:3000`

## Project Structure

```
clg_internshipa/
├── app/                      # Next.js App Router
│   ├── api/                  # API Routes
│   │   ├── cart/            # Cart management endpoints
│   │   ├── order/           # Order processing endpoints
│   │   ├── product/         # Product CRUD endpoints
│   │   └── user/            # User management endpoints
│   ├── cart/                # Shopping cart page
│   ├── my-orders/           # Order history page
│   ├── product/[id]/        # Dynamic product details page
│   ├── seller/              # Seller dashboard
│   └── all-products/        # Product listing page
├── components/              # Reusable React components
│   ├── ui/                  # Shadcn UI components
│   ├── Navbar.jsx           # Navigation component
│   ├── Footer.jsx           # Footer component
│   ├── ProductCard.jsx      # Product display card
│   └── OrderSummary.jsx     # Order checkout summary
├── context/                 # React Context providers
│   └── AppContext.jsx       # Global state management
├── models/                  # Mongoose database models
│   ├── Product.js           # Product schema
│   ├── Order.js             # Order schema
│   ├── User.js              # User schema
│   └── Address.js           # Address schema
├── lib/                     # Utility functions
├── public/                  # Static assets
└── next.config.js           # Next.js configuration
```

## API Endpoints

### Products
- `GET /api/product/list` - Retrieve all products
- `POST /api/product/create` - Create new product (Seller only)
- `PUT /api/product/update` - Update product (Seller only)
- `DELETE /api/product/delete` - Delete product (Seller only)

### Cart
- `POST /api/cart/update` - Update cart items
- `GET /api/user/data` - Get user cart data

### Orders
- `POST /api/order/create` - Place new order
- `GET /api/order/list` - Get user order history

### User
- `GET /api/user/data` - Get user profile and cart
- `GET /api/user/get-address` - Get user addresses
- `POST /api/user/add-address` - Add new address

## Database Schema

### Product Model
```javascript
{
  name: String,
  description: String,
  price: Number,
  offerPrice: Number,
  image: [String],
  category: String,
  sellerId: String,
  createdAt: Date
}
```

### Order Model
```javascript
{
  userId: String,
  items: [{
    product: ObjectId (ref: 'Product'),
    quantity: Number
  }],
  address: ObjectId (ref: 'Address'),
  amount: Number,
  paymentMethod: String,
  payment: Boolean,
  date: Date
}
```

### User Model
```javascript
{
  clerkId: String,
  email: String,
  fullName: String,
  cartItems: Object,
  createdAt: Date
}
```

## Key Features Implementation

### Cart Management
The cart system provides real-time synchronization between frontend and backend:
- Automatic validation removes deleted products
- Persistent storage in MongoDB
- Optimistic UI updates for better user experience
- Quantity controls with validation

### Order Processing
Orders are processed using an event-driven architecture:
- Integration with Inngest for reliable order processing
- Automatic calculation of subtotal, tax, and total
- Address validation before order placement
- Complete order history with product details

### Authentication System
Clerk provides secure authentication with:
- Social login support
- Email/password authentication
- Role-based access control (Customer/Seller)
- Protected API routes
- Session management

### Product Management
Comprehensive product management features:
- Multi-image upload support
- Rich text descriptions
- Category-based organization
- Search and filter capabilities
- Inventory tracking

## Development Guidelines

### Adding New Features
1. Create API endpoint in `app/api/`
2. Add corresponding database model in `models/`
3. Create UI components in `components/`
4. Update context if global state is needed
5. Add route in `app/` directory

### Code Style
- Use functional components with hooks
- Follow ESLint configuration
- Use TypeScript for type safety (optional)
- Implement error boundaries for error handling
- Add loading states for async operations

### Testing
```bash
# Run tests
npm test

# Run linting
npm run lint

# Build for production
npm run build
```

## Deployment

### Vercel (Recommended)
1. Push code to GitHub repository
2. Import project in Vercel dashboard
3. Configure environment variables
4. Deploy

### Manual Deployment
```bash
# Build the application
npm run build

# Start production server
npm start
```

## Environment Variables Reference

| Variable | Description | Required |
|----------|-------------|----------|
| `MONGODB_URI` | MongoDB connection string | Yes |
| `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` | Clerk public key | Yes |
| `CLERK_SECRET_KEY` | Clerk secret key | Yes |
| `NEXT_PUBLIC_CURRENCY` | Display currency symbol | No |
| `CLOUDINARY_API_KEY` | Cloudinary API key | No |
| `INNGEST_EVENT_KEY` | Inngest event key | No |

## Troubleshooting

### Images Not Loading
1. Verify image URLs in database
2. Check `next.config.js` includes correct domains
3. Ensure products are properly populated in order API
4. Check browser console for CORS errors

### Cart Not Updating
1. Verify MongoDB connection
2. Check user authentication status
3. Review API endpoint responses
3. Clear browser local storage and cookies

### Orders Not Placing
1. Confirm address is selected
2. Verify cart contains valid products
3. Check API logs for detailed errors
4. Ensure database connection is active

## Performance Optimization

- Images are optimized using Next.js Image component
- Server-side rendering for critical pages
- API route caching where appropriate
- Database query optimization with proper indexing
- Lazy loading for non-critical components

## Security Considerations

- All API routes protected with authentication
- Input validation on all forms
- SQL injection prevention with Mongoose
- XSS protection with React
- CSRF protection with token validation
- Secure session management with Clerk

## Contributing

1. Fork the repository
2. Create a feature branch
3. Commit your changes
4. Push to the branch
5. Create a Pull Request


## Support

For issues and questions:
- Open an issue on GitHub
- Contact the development team

## Acknowledgments

Built with Next.js, React, MongoDB, and various open-source libraries.