# Berks County Golf Carts - Replit Project Guide

## Overview
Berks County Golf Carts is a full-stack web application for a golf cart dealership, serving as both a marketing website and a business management platform. It includes inventory management, customer inquiries, rental systems, and comprehensive service information. The project aims to provide a robust online presence for showcasing golf carts, facilitating rentals and services, and managing customer interactions.

## User Preferences
Preferred communication style: Simple, everyday language.
Theme Colors: Primary theme color #0e2e55 (dark blue), Orange accent #ff6100 for buttons and highlights.
SEO Requirements: Complete sitemap.xml with all pages, towns, vehicles, images. Robots.txt allowing all bots and algorithms to crawl and index site.
Logo: Berks County Golf Carts logo (Berks County Golf Carts (3)_1753284044185.png) used as primary logo and favicon across all pages.

## System Architecture

### Frontend Architecture
- **Framework**: React with TypeScript using Vite
- **Routing**: Wouter for client-side routing
- **UI Library**: shadcn/ui components built on Radix UI primitives
- **Styling**: Tailwind CSS with CSS variables
- **State Management**: TanStack Query for server state management and caching
- **Form Handling**: React Hook Form with Zod validation

### Backend Architecture
- **Runtime**: Node.js with Express.js
- **Language**: TypeScript with ES modules
- **Database**: PostgreSQL (configured for Neon serverless)
- **ORM**: Drizzle ORM
- **Session Management**: PostgreSQL-backed sessions using connect-pg-simple
- **API Design**: RESTful endpoints with JSON responses

### Database Design
- **Primary Database**: PostgreSQL with Drizzle ORM
- **Schema Location**: `shared/schema.ts` for shared types
- **Migrations**: Managed through Drizzle Kit in `./migrations`
- **Connection**: Uses Neon serverless PostgreSQL via `@neondatabase/serverless`

### Key Components & Features
- **Core Pages**: Home, Inventory, Rentals, Services, About, Contact, Financing.
- **Shared Components**: Responsive navigation, footer, dynamic SEO meta tags, reusable UI components, global scroll-to-top hook.
- **Business Features**: Inventory display and categorization, contact system, rental and financing calculators, brand showcase.
- **SEO Optimization**: Comprehensive sitemap.xml and robots.txt configuration, structured data implementation (OrganizationSchema, VehicleSchema, location-specific schema), dynamic meta tags, and complete coverage of all Berks County municipalities with location-aware content.
- **UI/UX Decisions**: Consistent branding with specified theme colors, professional layout, responsive design for all devices, updated hero background images for visual consistency.

### Data Flow
- **Client-Server Communication**: Frontend uses TanStack Query for API calls; React Hook Form handles form submissions with Zod validation.
- **Database Operations**: Drizzle ORM for type-safe queries, Zod schemas for data integrity, Drizzle Kit for schema migrations.

### Deployment Strategy
- **Build Process**: Vite for frontend, esbuild for backend.
- **Environment**: Development with `tsx`, production with compiled JavaScript.
- **File Structure**: Monorepo with `client/`, `server/`, `shared/`, `attached_assets/`, `migrations/`, and `dist/` directories.

## External Dependencies

### UI and Styling
- **Radix UI**: Accessible component primitives
- **Tailwind CSS**: Utility-first CSS framework
- **Lucide React**: Icon library
- **shadcn/ui**: Pre-built component library

### Data and State Management
- **TanStack Query**: Server state management and caching
- **React Hook Form**: Form state management
- **Zod**: Runtime type validation
- **date-fns**: Date manipulation utilities

### Database and Backend
- **Drizzle ORM**: Type-safe SQL query builder
- **Neon**: Serverless PostgreSQL database
- **Express.js**: Web application framework
- **connect-pg-simple**: PostgreSQL session store

### Analytics & Tag Management
- **Google Tag Manager**: For managing tracking tags.
- **Google Analytics 4**: For website analytics.