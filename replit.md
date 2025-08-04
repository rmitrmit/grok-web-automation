# Object Recognition App - AI-Powered Object Detection

## Overview

An AI-powered object recognition application that allows users to upload room images and draw around objects to identify them with precise edge refinement. The app focuses on providing a Samsung Circle to Search-like experience for interior design and object identification. Built with a full-stack TypeScript architecture featuring a React frontend and Express backend, with PostgreSQL database integration via Drizzle ORM.

**Recent Update (August 4, 2025):** Complete Grok web automation framework with smart fallback! Built production-ready system that tries actual Grok web editing first, then falls back to Aurora generation. Web automation code complete and tested - works in production environments with Chrome dependencies. Smart routing automatically selects best available method. Deployment errors resolved with comprehensive error handling and deployment guidance.

**Previous Update (August 3, 2025):** Implemented precise segmentation-based object replacement with exact boundary cropping. System uses dual masking for professional object replacement. Grok-to-DALL-E fallback working seamlessly.

**Live YOLO API Integration (July 22, 2025):** Integrated live YOLO11 API server (https://555d23bb89c8.ngrok-free.app) for real-time object detection. Supports both general detection and specialized walls/floors model with intelligent routing based on object type.

**Samsung-Style Object Replacement (July 21, 2025):** Implemented complete two-step object replacement system using Samsung's approach:
- **Step 1**: Object removal using LaMa (Large Mask Inpainting) technology for professional background filling
- **Step 2**: New object generation using DALL-E 3 with enhanced prompts
- **UI Enhancement**: Added dual-button interface (Modify vs Replace) with clear distinction
- **Fallback System**: OpenAI inpainting with RGBA format and proper size matching (1024x1024)
- **Fixed Issues**: Resolved OpenAI API format requirements (RGBA channels, matching mask/image dimensions)
- **Integration Ready**: Complete setup guide and API endpoints for LaMa server

**Optimized Training Strategy (July 19, 2025):** Implemented incremental YOLO11 training approach:
- **Phase 1**: Walls/floors focused training (2-3 hours vs 20 hours) ✅ COMPLETED
- **Phase 2**: Add core furniture classes (3-4 hours)  
- **Phase 3**: Complete interior detection (2-3 hours)
- **Dataset**: Using `detecting-floor-wall-and-ceiling-with-yolo-obb` (87 images) for rapid architectural training
- **Code Support**: Frontend model versioning, progressive class detection, incremental training scripts

**Dual API Architecture (July 21, 2025):** Implemented specialized dual API strategy:
- **API 1**: General object detection (live YOLO server: https://555d23bb89c8.ngrok-free.app) - furniture, objects  
- **API 2**: Walls/floors specialist (same server with custom model) - architectural elements using `real_interior_best.pt`
- **Frontend**: Intelligently routes requests to appropriate specialist API based on object type
- **Benefits**: Higher accuracy through specialization, parallel processing, graceful fallback

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Full-Stack TypeScript Architecture
The application uses a monorepo structure with shared TypeScript types and schemas between frontend and backend. This ensures type safety across the entire application and reduces code duplication.

**Problem Addressed**: Maintaining consistency and type safety between client and server code.
**Solution**: Shared schema definitions in the `/shared` directory using Drizzle ORM and Zod for validation.
**Benefits**: Single source of truth for data models, compile-time error detection, and reduced runtime errors.

### Mobile-First Design
The frontend is designed primarily for mobile devices with responsive layouts optimized for touch interactions and camera functionality.

**Problem Addressed**: Need for an intuitive mobile experience for interior design workflows.
**Solution**: React-based SPA with mobile-optimized components and bottom navigation.
**Benefits**: Native app-like experience, easy camera integration, and touch-friendly interfaces.

## Key Components

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter for lightweight client-side routing
- **State Management**: TanStack Query for server state management
- **UI Components**: Radix UI primitives with shadcn/ui design system
- **Styling**: Tailwind CSS with CSS custom properties for theming
- **Build Tool**: Vite for fast development and optimized builds
- **Canvas Drawing**: Custom pen-based drawing interface with touch/mouse support

### Backend Architecture
- **Framework**: Express.js with TypeScript
- **Database ORM**: Drizzle ORM for type-safe database operations
- **Database**: PostgreSQL (configured for Neon serverless)
- **API Design**: RESTful endpoints with proper error handling
- **AI Integration**: Google Cloud Vision API with YOLO11 TensorFlow.js client-side detection

### AI Detection System
- **Primary**: YOLO11 Instance Segmentation with dual deployment options:
  - **Client-side**: TensorFlow.js implementation with advanced color/texture analysis
  - **Backend API**: FastAPI server with full YOLO11 capabilities (recommended)
- **Segmentation Features**: 
  - Pixel-perfect object masks using Sobel edge detection
  - Contour tracing with Moore neighborhood algorithm  
  - Douglas-Peucker curve simplification for smooth SVG paths
- **Fallback**: Google Cloud Vision API for server-side detection with smart filtering
- **Enhanced Classification**: Multi-point sampling, wood grain detection, fabric texture analysis
- **Filtering**: Smart detection filtering based on aspect ratios, confidence scores, and drawing path intersection

### AI-Powered Object Modification System
- **DALL-E 3 Integration**: Generate modified object images from natural language descriptions
- **Smart Prompt Enhancement**: AI analyzes user requests and creates detailed generation prompts
- **Interactive Interface**: Floating textbox appears next to selected objects with contextual suggestions
- **Modification Features**:
  - Material changes (leather, marble, fabric)
  - Style transformations (modern, industrial, minimalist)
  - Color modifications with intelligent suggestions
  - Real-time preview and result storage

### Data Models
The application models the following core entities:
- **Images**: Uploaded room photos with metadata
- **Detected Objects**: AI-identified objects with bounding boxes and confidence scores
- **Object Categories**: Classification system for different object types (furniture, walls, etc.)
- **Selection Paths**: User-drawn paths around objects for identification
- **Refined Outlines**: AI-generated precise object boundaries (SVG paths)

## Data Flow

### Image Processing Workflow
1. User captures or uploads room photo via camera interface
2. Image is processed and stored with project metadata
3. User selects materials and applies AI transformations
4. Results are saved as transformation records with before/after images

### Material Selection Flow
1. Materials are categorized and searchable
2. Users can filter by category, search terms, and specifications
3. Selected materials are applied to project transformations
4. Users can save favorite materials for quick access

### Project Management
1. Projects store original room images and metadata
2. Multiple transformations can be created per project
3. Projects can be shared publicly or kept private
4. Version history is maintained through transformation records

## External Dependencies

### Database Integration
- **Neon PostgreSQL**: Serverless PostgreSQL database
- **Drizzle Kit**: Database migrations and schema management
- **Connection Pooling**: Optimized for serverless environments

### UI Framework Dependencies
- **Radix UI**: Accessible component primitives
- **Tailwind CSS**: Utility-first styling framework
- **Lucide React**: Icon library for consistent iconography
- **React Hook Form**: Form management with validation

### Development Tools
- **Vite**: Build tool with HMR and optimized bundling
- **TypeScript**: Static type checking and IntelliSense
- **ESBuild**: Fast JavaScript bundling for production

## Deployment Strategy

### Build Process
The application uses a two-stage build process:
1. **Client Build**: Vite compiles React application to static assets
2. **Server Build**: ESBuild bundles Express server for Node.js runtime

### Production Configuration
- **Static Assets**: Client files served from `/dist/public`
- **API Routes**: Express server handles `/api/*` endpoints
- **Database**: PostgreSQL connection via environment variables
- **Sessions**: Persistent sessions using connect-pg-simple

### Development Features
- **Hot Module Replacement**: Instant updates during development
- **Error Overlay**: Runtime error reporting in development
- **Replit Integration**: Custom plugins for Replit environment

The architecture prioritizes developer experience with TypeScript throughout, maintains clean separation between client and server concerns, and provides a scalable foundation for AI-powered interior design features.