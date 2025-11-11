# MedAI App - Comprehensive Guide

## 🎯 Quick Start

The MedAI application has been successfully created and is running on your local development server. 

### Access the Application

- **URL**: [http://localhost:3000](http://localhost:3000)
- **Network**: [http://192.168.18.121:3000](http://192.168.18.121:3000)

### Default Login Credentials

Use any email and password to login:
- **Email**: test@example.com
- **Password**: password123

## 📱 Features Overview

### 1. Dashboard (`/dashboard`)
The main hub featuring:
- Key statistics (Images analyzed, Generated, Storage used, Success rate)
- Quick access cards to all modules
- Recent activity log
- Responsive grid layout

**Keyboard Shortcut**: Use `Ctrl+K` to open the Command Palette from any page

### 2. Image Generation (`/generate`)
Generate medical images from text prompts:
- **Models**: Medical Gen v1 (fast), Medical Gen v2 (high quality)
- **Resolutions**: 512x512, 768x768, 1024x1024
- **Features**: Real-time preview, progress indication
- **API**: `POST /api/ai/generate`

### 3. Diagnostic Analysis (`/analyze`)
Analyze medical images for anomalies:
- Anomaly detection with severity levels (Low/Medium/High/Critical)
- Confidence scoring
- Clinical recommendations
- Detailed location mapping
- **API**: `POST /api/ai/analyze`

### 4. Image Editing (`/edit`)
Advanced image enhancement tools:
- Brightness/Contrast/Saturation adjustment
- Blur and clarity controls
- Real-time preview with filters applied
- Download edited images
- Supports: Clarity enhancement, Noise reduction, Segmentation, Color correction

### 5. Medical Bot (`/bot`)
AI-powered conversational assistant:
- Real-time messaging interface
- Context-aware responses
- Image attachment support
- Conversation history
- **API**: `POST /api/bot/message`

### 6. Image Library (`/library`)
Manage and organize medical images:
- Browse all uploaded images
- View detailed metadata
- NSFW safety scoring
- Tag-based organization
- Download and delete options

### 7. Settings (`/settings`)
User configuration:
- Notification preferences
- Privacy & security settings
- Two-factor authentication
- Account management
- Theme customization (Light/Dark/Auto)

## 🎨 Design Elements

### Color Palette
```
Primary Cyan:    #72bcd4 (Light)
Primary Dark:    #468789 (Dark)
Accent Cyan:     #00d4ff (Bright)
Background:      #0f172a (Dark Slate)
Glow Effect:     rgba(0, 255, 255, 0.05)
```

### UI Components

#### Button Variants
- **Primary** (Cyan gradient): Main actions
- **Secondary** (Slate): Alternative actions
- **Outline** (Cyan border): Secondary with emphasis
- **Ghost** (Minimal): Subtle interactions

#### Cards
- Futuristic design with subtle glow effects
- Interactive hover animations
- Gradient backgrounds with transparency
- Smooth transitions and micro-interactions

#### FloatingDock Navigation
- Collapsible navigation at bottom of screen
- Icon-based with labels on expand
- Active state indicators with glowing effects
- Quick access to all modules

#### Command Palette
- Press `Ctrl+K` to open
- Quick search across all commands
- Arrow keys to navigate
- Enter to execute

## 🔐 Authentication Flow

1. **Login** (`/`) - Email & password authentication
2. **Dashboard Access** - User redirected to dashboard after login
3. **Token Storage** - JWT token stored in localStorage
4. **API Authorization** - Token automatically added to all requests
5. **Logout** - Token cleared, redirect to login

## 📡 API Architecture

### Base URL
```
http://localhost:3000/api
```

### Authentication Endpoints
```typescript
POST /auth/login              // Login user
POST /auth/register           // Create account
POST /auth/logout             // Logout user
```

### Image Endpoints
```typescript
GET    /images                // List all images
POST   /images/upload         // Upload new image
DELETE /images/:id            // Delete image
GET    /images/:id            // Get image details
```

### AI Service Endpoints
```typescript
POST /ai/generate             // Generate medical image
POST /ai/analyze/:imageId     // Analyze image
POST /ai/nsfw/:imageId        // Check NSFW score
```

### Bot Endpoints
```typescript
POST /bot/message             // Send message
GET  /bot/conversation/:id    // Get conversation
```

## 💾 Data Models

### User
```typescript
{
  id: string;
  email: string;
  name: string;
  createdAt: Date;
}
```

### MedicalImage
```typescript
{
  id: string;
  userId: string;
  filename: string;
  url: string;
  diagnosis?: string;
  nsfwScore: number;
  isClean: boolean;
  uploadedAt: Date;
  tags: string[];
  editedVersions?: MedicalImage[];
}
```

### DiagnosticAnalysis
```typescript
{
  id: string;
  imageId: string;
  anomalies: Anomaly[];
  confidence: number;
  recommendations: string[];
  analyzedAt: Date;
}
```

### Anomaly
```typescript
{
  type: string;
  severity: 'low' | 'medium' | 'high' | 'critical';
  location: string;
  confidence: number;
  description: string;
}
```

## 🚀 Deployment Instructions

### Development
```bash
# Install dependencies
npm install

# Start dev server
npm run dev

# Access at http://localhost:3000
```

### Production Build
```bash
# Build for production
npm run build

# Start production server
npm start
```

### Docker Deployment
```dockerfile
FROM node:18-alpine
WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .
RUN npm run build

EXPOSE 3000
CMD ["npm", "start"]
```

Build and run:
```bash
docker build -t medai-app .
docker run -p 3000:3000 medai-app
```

### Environment Variables
Create `.env.local` file:
```env
NEXT_PUBLIC_API_URL=http://localhost:3000
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your-secret-key-here
DATABASE_URL=postgresql://user:password@localhost/medai
AI_API_KEY=your-ai-model-api-key
AWS_ACCESS_KEY_ID=your-aws-key
AWS_SECRET_ACCESS_KEY=your-aws-secret
```

## 🎓 Code Organization

### State Management (Zustand)
```typescript
// Use the app store for global state
import { useAppStore } from '@/lib/store/appStore';

const { user, setUser, images, addImage } = useAppStore();
```

### API Service
```typescript
// Use pre-configured API client
import { authService, aiService, imageService, botService } from '@/lib/services/api';

// Example usage
const result = await aiService.generateImage(prompt, model, resolution);
```

### Type Definitions
```typescript
// All types are in src/types/index.ts
import type { User, MedicalImage, DiagnosticAnalysis } from '@/types';
```

## 🔧 Customization

### Adding a New Module

1. Create component in `src/components/modules/YourModule.tsx`
2. Add route in `src/app/your-route/page.tsx`
3. Update navigation in `src/lib/utils/constants.ts`
4. Add API endpoint in `src/app/api/your-route/route.ts`

### Styling

- Use Tailwind CSS classes
- Custom theme in `tailwind.config.ts`
- Global styles in `src/styles/globals.css`
- Component-specific styles inline with Tailwind

### Adding Animations

- Use Framer Motion for complex animations
- Simple CSS transitions for basic effects
- Animations should be 200-400ms duration
- Always provide accessibility considerations

## 🐛 Troubleshooting

### Development Server Won't Start
```bash
# Clear cache and rebuild
rm -rf .next node_modules
npm install
npm run dev
```

### API Requests Failing
- Check if server is running on port 3000
- Verify API endpoints in `src/lib/services/api.ts`
- Check browser console for errors
- Ensure CORS headers are correct

### Styling Issues
- Clear browser cache (Ctrl+Shift+Delete)
- Rebuild Tailwind CSS: `npm run build`
- Check for conflicting CSS classes
- Verify `tailwind.config.ts` configuration

### Performance Issues
- Check Network tab in DevTools
- Use Next.js Image component for images
- Implement code splitting for large modules
- Profile with Chrome DevTools Performance tab

## 📚 Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://react.dev)
- [Tailwind CSS](https://tailwindcss.com)
- [Framer Motion](https://www.framer.com/motion/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)

## 🤝 Support & Contact

For issues, feature requests, or questions:
- Create an issue on GitHub
- Email: support@medai.app
- Documentation: https://docs.medai.app

## 📝 Version Info

- **Next.js**: 16.0.1
- **React**: 19.2.0
- **Node.js**: 18+ recommended
- **npm**: 10+ recommended

---

**Happy coding! 🚀**
