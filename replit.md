# Overview

This is a full-stack web application for "Taha Khan SMM Services" - a social media marketing service provider. The application is built as a modern single-page application with a React frontend and Express backend, designed to showcase SMM services and handle customer inquiries. The site features a professional landing page with sections for services, company information, and contact forms.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Styling**: Tailwind CSS with custom CSS variables for theming
- **UI Components**: Shadcn/ui component library built on Radix UI primitives
- **Routing**: Wouter for client-side routing
- **State Management**: TanStack Query (React Query) for server state management
- **Build Tool**: Vite for development and production builds

## Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **Development Setup**: TSX for TypeScript execution in development
- **Storage Interface**: Abstract storage interface with in-memory implementation
- **API Structure**: RESTful API with `/api` prefix for all endpoints

## Database Design
- **ORM**: Drizzle ORM for type-safe database operations
- **Schema**: PostgreSQL schema with users table containing id, username, and password fields
- **Migrations**: Drizzle Kit for schema migrations and database management
- **Connection**: Configured for PostgreSQL with Neon Database serverless driver

## Development and Build System
- **Monorepo Structure**: Shared code in `/shared` directory for types and schemas
- **Path Aliases**: Configured aliases for clean imports (@/, @shared/, @assets/)
- **Hot Reload**: Vite HMR integration with Express server in development
- **Production Build**: Separate client and server builds with esbuild for server bundling

## UI/UX Design Decisions
- **Design System**: Dark theme with golden accent colors (primary: hsl(51 100% 50%))
- **Component Architecture**: Modular component structure with reusable UI primitives
- **Responsive Design**: Mobile-first approach with Tailwind CSS breakpoints
- **Accessibility**: Built on Radix UI primitives for keyboard navigation and screen reader support

## Key Features
- **Landing Page**: Hero section, about, services showcase, why choose us, and contact form
- **Contact Management**: Form handling with toast notifications for user feedback
- **Smooth Scrolling**: Navigation with smooth scroll behavior to different sections
- **Professional Branding**: Consistent golden gradient theme throughout the application

# External Dependencies

## Core Framework Dependencies
- **React Ecosystem**: React 18, React DOM, React Hook Form with Zod validation
- **Backend Framework**: Express.js with TypeScript support
- **Database**: Drizzle ORM with PostgreSQL dialect, Neon Database serverless driver

## UI and Styling
- **Component Library**: Complete Radix UI component suite (dialogs, dropdowns, forms, etc.)
- **Styling**: Tailwind CSS with PostCSS and Autoprefixer
- **Icons**: Lucide React for consistent iconography, React Icons for social media icons
- **Fonts**: Google Fonts integration (Inter, Architects Daughter, DM Sans, Fira Code, Geist Mono)

## Development Tools
- **Build Tools**: Vite with React plugin, esbuild for server bundling
- **Database Tools**: Drizzle Kit for migrations and schema management
- **Session Management**: connect-pg-simple for PostgreSQL session storage
- **Development Utilities**: Replit-specific plugins for error handling and debugging

## Utility Libraries
- **State Management**: TanStack React Query for server state
- **Form Handling**: React Hook Form with Hookform resolvers
- **Styling Utilities**: Class Variance Authority, clsx, tailwind-merge
- **Date Handling**: date-fns for date manipulation
- **Validation**: Zod with Drizzle-Zod integration
- **UI Enhancements**: CMDK for command interfaces, Embla Carousel for carousels