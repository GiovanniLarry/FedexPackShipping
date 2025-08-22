# Overview

FedPack is a modern package tracking application that helps users track their shipments from multiple carriers in one centralized location. The application provides a sleek, dark-themed interface with real-time tracking updates, multi-language support, and comprehensive package management features. Built as a full-stack web application with React frontend and Express backend, it offers both web and mobile-responsive experiences for tracking packages with visual status indicators and detailed tracking history.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
The client-side is built with React 18 using TypeScript and follows a component-based architecture. The application uses Vite as the build tool and development server, providing fast hot module replacement and optimized builds. The UI is constructed with shadcn/ui components built on top of Radix UI primitives, ensuring accessibility and consistent design patterns. State management is handled through TanStack Query for server state and React hooks for local state.

The routing system uses Wouter for client-side navigation, keeping the bundle size minimal while providing essential routing capabilities. The application implements a responsive design using Tailwind CSS with custom CSS variables for theming, supporting both light and dark modes with a default dark theme.

## Backend Architecture
The server is built with Express.js and follows RESTful API conventions. The application uses a modular approach with separate route handlers and storage abstractions. The current implementation includes both in-memory storage for development and database integration capabilities through Drizzle ORM.

The server implements middleware for request logging, JSON parsing, and error handling. Static file serving is handled differently between development and production environments, with Vite middleware integration for development and standard Express static serving for production builds.

## Data Storage
The application uses PostgreSQL as the primary database with Drizzle ORM for type-safe database operations. The schema includes three main entities: users, packages, and tracking events. The database configuration supports both local development and cloud deployments through Neon Database integration.

Database migrations are managed through Drizzle Kit, and the schema is defined using Drizzle's PostgreSQL adapter with proper relationships between entities. The storage layer implements an interface-based approach, allowing for different storage implementations (current memory storage for development, database storage for production).

## Authentication and Authorization
The current architecture includes user entities in the database schema but implements a simplified authentication approach. The application supports user creation and identification through username-based systems, with session management capabilities through connect-pg-simple for PostgreSQL session storage.

## External Dependencies
- **UI Framework**: shadcn/ui components with Radix UI primitives for accessible UI components
- **Database**: Neon Database (@neondatabase/serverless) for cloud PostgreSQL hosting
- **ORM**: Drizzle ORM with PostgreSQL dialect for type-safe database operations  
- **Styling**: Tailwind CSS for utility-first styling with custom design system
- **State Management**: TanStack React Query for server state management and caching
- **Routing**: Wouter for lightweight client-side routing
- **Build Tools**: Vite for development and build processes with TypeScript support
- **Session Storage**: connect-pg-simple for PostgreSQL-backed session management
- **Date Handling**: date-fns for date formatting and manipulation
- **Development Tools**: Replit-specific plugins for development environment integration