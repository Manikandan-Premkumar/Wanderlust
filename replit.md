# Overview

This is a full-stack travel platform called WanderMap that provides information about destinations, hotels, and attractions worldwide. The application features an interactive map interface, travel planning tools, and comprehensive destination guides. Users can explore both popular destinations and underrated cities, view accommodations across different budget ranges (from $18-$899/night), check attractions, and find the best times to visit various locations.

## Recent Updates (August 2025)
- Added 6 underrated destinations: Porto (Portugal), Lviv (Ukraine), Tallinn (Estonia), Penang (Malaysia), Plovdiv (Bulgaria), and Valparaíso (Chile)
- Expanded hotel database with budget-friendly options across all price ranges
- Implemented budget filtering system for accommodations (Budget, Mid-range, Luxury, Ultra-luxury)
- Added "Hidden Gems" toggle in destinations section to showcase underrated cities
- Enhanced hotel cards with budget category badges and improved visual design
- Created individual destination detail pages with comprehensive information
- Integrated news API with destination-specific recent updates and travel news
- Added direct hotel booking links that redirect to official booking sites
- Enhanced map markers with clickable popups linking to destination pages
- Implemented dynamic routing system for destination pages (/destination/:id)
- Expanded global coverage with 15+ new destinations including India, UK, UAE, Australia, China, and more
- Added comprehensive Indian destinations: New Delhi, Mumbai, Rajasthan, Kerala, and Goa
- Included major international cities: London, Dubai, Sydney, Cape Town, Beijing, Istanbul, Cairo, Rio, Marrakech, and Singapore
- Added 20+ new hotels across all budget ranges for new destinations
- Created 15+ new attractions for popular countries and cities

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React with TypeScript using Vite as the build tool
- **Routing**: Wouter for client-side routing
- **UI Framework**: Shadcn/ui components built on Radix UI primitives
- **Styling**: Tailwind CSS with custom CSS variables for theming
- **State Management**: TanStack Query (React Query) for server state management
- **Map Integration**: Leaflet with react-leaflet for interactive maps
- **Form Handling**: React Hook Form with Zod validation

## Backend Architecture
- **Runtime**: Node.js with Express.js server
- **Language**: TypeScript with ES modules
- **Development**: TSX for running TypeScript in development
- **Build Process**: ESBuild for production bundling
- **Data Layer**: In-memory storage with interface for future database integration

## Data Storage
- **Current**: Memory-based storage using Map data structures
- **Schema**: Drizzle ORM with PostgreSQL schema definitions
- **Database Ready**: Configured for Neon Database with connection pooling
- **Migration**: Drizzle Kit for schema migrations

## API Design
- **Pattern**: RESTful API endpoints under `/api` prefix
- **Resources**: Destinations, Hotels, and Attractions with CRUD operations
- **Query Support**: Filtering hotels by destination, searching attractions by location
- **Error Handling**: Centralized error middleware with proper HTTP status codes

## Development Tools
- **Hot Reload**: Vite HMR for frontend, custom middleware for backend
- **Type Safety**: Shared TypeScript schemas between frontend and backend
- **Path Aliases**: Configured aliases for clean imports (@/, @shared/, @assets/)
- **Code Quality**: ESLint and TypeScript strict mode

## Monorepo Structure
- `client/`: React frontend application
- `server/`: Express.js backend API
- `shared/`: Common TypeScript schemas and types
- Single package.json with unified dependency management

# External Dependencies

## Database & ORM
- **Neon Database**: Serverless PostgreSQL database platform
- **Drizzle ORM**: Type-safe database toolkit with schema definitions
- **Connection**: @neondatabase/serverless for serverless database connections

## UI & Design
- **Radix UI**: Headless component primitives for accessible UI
- **Tailwind CSS**: Utility-first CSS framework
- **Lucide Icons**: SVG icon library
- **Embla Carousel**: Touch-friendly carousel component

## Maps & Geolocation
- **Leaflet**: Open-source interactive map library
- **React Leaflet**: React components for Leaflet maps
- **CDN Assets**: Leaflet CSS and marker images from CDN

## Development & Build
- **Vite**: Frontend build tool and dev server
- **ESBuild**: Fast JavaScript bundler for production
- **TSX**: TypeScript execution for development
- **Replit Integration**: Development environment plugins

## Utilities
- **Date-fns**: Date manipulation and formatting
- **Class Variance Authority**: CSS class variant management
- **CLSX & Tailwind Merge**: Conditional CSS class handling
- **Nanoid**: URL-safe unique string ID generator

## Image Assets
- **Unsplash**: External image hosting for destination and hotel photos
- **CDN Delivery**: Images served via Unsplash CDN with optimization parameters