# Overview

This is a complete inventory management web application for a fashion store called "Laroza" that specializes in dress information and stock management. The application is built as a full-stack web application with a React TypeScript frontend and Express.js backend, designed specifically for Arabic-speaking users with RTL (Right-to-Left) layout support.

The system allows staff to manage dress inventory including model information, specifications, pricing, colors, sizes, and stock quantities. It features a comprehensive CRUD interface for dress management with image upload capabilities and detailed color/size tracking.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript using Vite as the build tool
- **UI Library**: Radix UI components with shadcn/ui design system
- **Styling**: Tailwind CSS with custom Arabic font (Cairo) and RTL layout support
- **State Management**: TanStack Query for server state management
- **Form Handling**: React Hook Form with Zod validation
- **Routing**: Wouter for lightweight client-side routing
- **Internationalization**: Full Arabic interface with RTL layout direction

## Backend Architecture
- **Runtime**: Node.js with Express.js framework
- **Language**: TypeScript with ES modules
- **Data Validation**: Drizzle-Zod for schema validation
- **File Storage**: Local file system for image uploads with Multer
- **API Design**: RESTful API with JSON responses
- **Error Handling**: Centralized error handling middleware

## Data Storage Solutions
- **Database**: PostgreSQL with Drizzle ORM
- **Connection**: Neon Database serverless PostgreSQL
- **Schema Management**: Drizzle Kit for migrations and schema management
- **Data Structure**: 
  - Single `dresses` table with JSONB columns for complex color/size data
  - Hierarchical structure: Dress → Colors → Sizes with quantities
  - UUID primary keys for all entities

## Authentication and Authorization
- Currently implements basic session management setup (connect-pg-simple for session storage)
- No active authentication system implemented in current codebase
- Session infrastructure prepared for future auth implementation

## Key Features Architecture
- **Inventory Management**: Complete CRUD operations for dress data
- **Color/Size System**: Dynamic nested structure allowing multiple colors per dress, multiple sizes per color
- **Image Handling**: File upload with preview, validation, and storage
- **Search & Filtering**: Prepared infrastructure for advanced search and filtering capabilities
- **Responsive Design**: Mobile-first approach with desktop optimization
- **Arabic Localization**: Complete RTL support with Arabic typography

## Development Patterns
- **Component Structure**: Modular component architecture with UI components separated from business logic
- **Type Safety**: Full TypeScript implementation with shared types between client and server
- **Code Organization**: Clear separation between client, server, and shared code
- **Form Management**: Comprehensive form handling with validation and error display
- **State Management**: Server state handled by TanStack Query, local UI state by React hooks

# External Dependencies

## Database Services
- **Neon Database**: Serverless PostgreSQL hosting
- **Drizzle ORM**: Database ORM and query builder
- **Drizzle Kit**: Database schema management and migrations

## UI and Styling
- **Radix UI**: Unstyled, accessible UI primitives
- **Tailwind CSS**: Utility-first CSS framework
- **Lucide React**: Icon library
- **Google Fonts**: Cairo font family for Arabic typography

## Development Tools
- **Vite**: Frontend build tool and development server
- **TypeScript**: Type checking and development experience
- **ESBuild**: Backend bundling for production builds
- **TanStack Query**: Server state management and caching

## File Upload and Processing
- **Multer**: File upload middleware for Express
- **React Dropzone**: Drag-and-drop file upload interface

## Form and Validation
- **React Hook Form**: Form state management
- **Zod**: Schema validation
- **Hookform Resolvers**: Integration between React Hook Form and Zod

## Utility Libraries
- **Date-fns**: Date manipulation and formatting
- **Class Variance Authority**: Utility for creating component variants
- **clsx**: Conditional CSS class handling
- **Nanoid**: Unique ID generation