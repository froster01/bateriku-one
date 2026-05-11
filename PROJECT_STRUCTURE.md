# Project Structure Documentation

## Overview

This is a Laravel Livewire Starter Kit project built with modern Laravel ecosystem tools. It provides a complete authentication system with profile management, two-factor authentication, and a responsive UI using Livewire Flux UI components.

**Project Name:** Laravel Livewire Starter Kit  
**Framework:** Laravel v13.7  
**PHP Version:** 8.3+  
**UI Framework:** Livewire v4 + Flux UI v2  
**Testing:** Pest v4  
**Styling:** Tailwind CSS v4

---

## Directory Structure

```
test/
├── .claude/                          # Claude AI configuration
├── .cursor/                          # Cursor AI configuration
│   └── skills/                       # AI assistant skills
│       ├── fluxui-development/
│       ├── fortify-development/
│       ├── laravel-best-practices/
│       ├── livewire-development/
│       ├── pest-testing/
│       └── tailwindcss-development/
├── .github/                          # GitHub workflows
│   └── workflows/
├── .kilo/                            # Kilo AI configuration (if present)
├── app/                              # Application core code
│   ├── Actions/                      # Domain actions
│   │   └── Fortify/                  # Laravel Fortify actions
│   │       ├── CreateNewUser.php
│   │       └── ResetUserPassword.php
│   ├── Concerns/                     # Reusable traits
│   │   ├── PasswordValidationRules.php
│   │   └── ProfileValidationRules.php
│   ├── Http/                         # HTTP layer
│   │   └── Controllers/
│   │       └── Controller.php
│   ├── Livewire/                     # Livewire components
│   │   └── Actions/
│   │       └── Logout.php
│   ├── Models/                       # Eloquent models
│   │   └── User.php
│   └── Providers/                    # Service providers
│       ├── AppServiceProvider.php
│       └── FortifyServiceProvider.php
├── bootstrap/                        # Bootstrap files
│   ├── app.php
│   ├── cache/
│   │   ├── packages.php
│   │   └── services.php
│   └── providers.php
├── config/                           # Configuration files
│   ├── app.php
│   ├── auth.php
│   ├── cache.php
│   ├── database.php
│   ├── filesystems.php
│   ├── fortify.php
│   ├── logging.php
│   ├── mail.php
│   ├── queue.php
│   ├── services.php
│   └── session.php
├── database/                         # Database files
│   ├── factories/                    # Model factories
│   │   └── UserFactory.php
│   ├── migrations/                   # Database migrations
│   │   ├── 0001_01_01_000000_create_users_table.php
│   │   ├── 0001_01_01_000001_create_cache_table.php
│   │   ├── 0001_01_01_000002_create_jobs_table.php
│   │   └── 2025_08_14_170933_add_two_factor_columns_to_users_table.php
│   └── seeders/                      # Database seeders
│       └── DatabaseSeeder.php
├── public/                           # Public web root
│   ├── build/                        # Compiled assets
│   │   └── assets/
│   ├── index.php                     # Application entry point
│   ├── .htaccess                     # Apache configuration
│   ├── apple-touch-icon.png
│   ├── favicon.ico
│   ├── favicon.svg
│   └── robots.txt
├── resources/                        # Application resources
│   ├── css/                          # Stylesheets
│   ├── js/                           # JavaScript files
│   └── views/                        # Blade templates
│       ├── components/               # Blade components
│       │   ├── app-logo.blade.php
│       │   ├── app-logo-icon.blade.php
│       │   ├── auth-header.blade.php
│       │   ├── auth-session-status.blade.php
│       │   ├── desktop-user-menu.blade.php
│       │   └── placeholder-pattern.blade.php
│       ├── flux/                     # Flux UI components
│       │   ├── icon/
│       │   └── navlist/
│       ├── layouts/                  # Layout templates
│       │   ├── app.blade.php
│       │   ├── app/
│       │   │   ├── header.blade.php
│       │   │   └── sidebar.blade.php
│       │   └── auth/
│       │       ├── card.blade.php
│       │       ├── simple.blade.php
│       │       └── split.blade.php
│       ├── pages/                    # Page templates
│       │   ├── auth/
│       │   └── settings/
│       │       └── two-factor/
│       ├── partials/                 # Partial templates
│       ├── dashboard.blade.php
│       └── welcome.blade.php
├── routes/                           # Route definitions
│   ├── console.php                   # Console routes
│   ├── settings.php                  # Settings routes
│   └── web.php                       # Web routes
├── storage/                          # Application storage
│   ├── app/
│   ├── framework/
│   └── logs/
├── tests/                            # Test files
│   ├── Feature/                      # Feature tests
│   │   ├── Auth/
│   │   │   ├── AuthenticationTest.php
│   │   │   ├── EmailVerificationTest.php
│   │   │   ├── PasswordConfirmationTest.php
│   │   │   ├── PasswordResetTest.php
│   │   │   ├── RegistrationTest.php
│   │   │   └── TwoFactorChallengeTest.php
│   │   ├── Settings/
│   │   │   ├── ProfileUpdateTest.php
│   │   │   └── SecurityTest.php
│   │   ├── DashboardTest.php
│   │   └── ExampleTest.php
│   ├── Unit/                         # Unit tests
│   │   └── ExampleTest.php
│   ├── Pest.php                      # Pest configuration
│   └── TestCase.php                  # Base test case
├── vendor/                           # Composer dependencies
├── .editorconfig                     # Editor configuration
├── .env                              # Environment variables (local)
├── .env.example                      # Environment variables template
├── .gitattributes                    # Git attributes
├── .gitignore                        # Git ignore rules
├── .mcp.json                         # MCP server configuration
├── .npmrc                            # npm configuration
├── AGENTS.md                         # AI agent guidelines
├── boost.json                        # Laravel Boost configuration
├── artisan                           # Artisan CLI tool
├── composer.json                     # PHP dependencies
├── composer.lock                     # Locked PHP dependencies
├── package.json                      # Node.js dependencies
├── package-lock.json                 # Locked Node.js dependencies
├── phpunit.xml                       # PHPUnit configuration
├── pint.json                         # Laravel Pint configuration
└── vite.config.js                    # Vite build configuration
```

---

## Key Files & Their Purposes

### Root Configuration Files

| File | Purpose |
|------|---------|
| `composer.json` | PHP package dependencies and scripts |
| `package.json` | Node.js dependencies and build scripts |
| `boost.json` | Laravel Boost configuration (AI tools and skills) |
| `vite.config.js` | Vite frontend build configuration |
| `phpunit.xml` | Testing configuration |
| `pint.json` | Code formatting configuration |
| `.env.example` | Environment variables template |
| `artisan` | Laravel CLI tool |
| `AGENTS.md` | AI agent guidelines and rules |

### Core Application Directories

#### `/app` - Application Code
- **Actions/**: Domain actions and business logic
- **Concerns/**: Reusable traits for validation rules
- **Http/**: Controllers and HTTP layer
- **Livewire/**: Livewire components for dynamic UI
- **Models/**: Eloquent ORM models
- **Providers/**: Service providers for Laravel services

#### `/config` - Configuration Files
Contains all Laravel configuration files for authentication, database, caching, sessions, etc.

#### `/database` - Database Layer
- **factories/**: Model factories for testing
- **migrations/**: Database schema migrations
- **seeders/**: Database seeders for initial data

#### `/resources` - Frontend Resources
- **css/**: Tailwind CSS stylesheets
- **js/**: JavaScript files
- **views/**: Blade templates organized by components, layouts, and pages

#### `/routes` - Route Definitions
- **web.php**: Main web routes
- **settings.php**: Settings page routes
- **console.php**: Artisan console commands

#### `/tests` - Test Suite
- **Feature/**: Feature tests for authentication and settings
- **Unit/**: Unit tests for individual components
- Uses **Pest** testing framework

---

## Technology Stack

### Backend
- **PHP 8.3+** - Programming language
- **Laravel 13.7** - PHP framework
- **Laravel Fortify 1.34** - Authentication backend
- **Laravel Tinker 3.0** - REPL for Laravel
- **Laravel Boost 2.2** - AI-powered development tools (dev)

### Frontend
- **Livewire 4.1** - Full-stack framework for dynamic UIs
- **Flux UI 2.13.1** - Modern UI component library
- **Tailwind CSS 4.0** - Utility-first CSS framework
- **Vite 8.0** - Frontend build tool
- **Alpine.js** - Lightweight JavaScript framework (included with Livewire)

### Development Tools
- **Laravel Pint 1.27** - Code formatter
- **Laravel Pail 1.2.5** - Real-time log viewer (dev)
- **Laravel Sail 1.53** - Docker local development environment (dev)
- **Pest 4.7** - Elegant testing framework
- **Faker 1.24** - Test data generator (dev)

---

## Available Commands

### Composer Scripts
```bash
composer setup           # Install and setup the entire project
composer dev             # Run development server, queue, logs, and Vite
composer lint            # Format code with Pint
composer lint:check      # Check code formatting without fixing
composer ci:check        # Run CI checks (formatting + tests)
composer test            # Run all tests with formatting check
```

### npm Scripts
```bash
npm run build           # Build assets for production
npm run dev             # Start Vite development server
```

### Artisan Commands
```bash
php artisan serve                # Start development server
php artisan route:list           # List all routes
php artisan migrate              # Run database migrations
php artisan test                 # Run tests
php artisan config:show app.name # Show config value
```

---

## Database Schema

### Tables
- **users** - User accounts with two-factor authentication support
- **cache** - Application cache storage
- **jobs** - Queue jobs storage

### User Model
- Standard Laravel User model with two-factor authentication
- Includes email verification and password reset capabilities

---

## Authentication Features

- User registration and login
- Email verification
- Password reset
- Two-factor authentication (2FA)
- Password confirmation for sensitive actions
- Profile management
- Security settings

---

## Active Skills & AI Configuration

### Boost Skills (from boost.json)
1. **fortify-development** - Laravel Fortify development guidelines
2. **laravel-best-practices** - Laravel coding standards and best practices
3. **fluxui-development** - Flux UI component development
4. **livewire-development** - Livewire component development
5. **pest-testing** - Pest testing framework guidelines
6. **tailwindcss-development** - Tailwind CSS styling guidelines

### Supported AI Agents
- Cursor
- Claude Code

---

## Key Features

1. **Complete Authentication System** - Powered by Laravel Fortify
2. **Modern UI Components** - Built with Livewire Flux UI
3. **Two-Factor Authentication** - Enhanced security with 2FA
4. **Profile Management** - User profile and settings pages
5. **Responsive Design** - Mobile-first with Tailwind CSS
6. **Real-time Development** - Hot module replacement with Vite
7. **Comprehensive Testing** - Full test coverage with Pest
8. **Code Quality** - Automated formatting with Laravel Pint
9. **AI-Powered Development** - Integrated with Laravel Boost

---

## Development Workflow

1. **Setup**: Run `composer setup` to install and configure everything
2. **Development**: Run `composer dev` for all development services
3. **Testing**: Run `composer test` to ensure code quality
4. **Building**: Run `npm run build` for production assets
5. **Deployment**: Deploy to Laravel Cloud or traditional servers

---

## Important Notes

- The project uses PHP 8.3+ (check composer.json for exact requirements)
- All new code must follow Laravel Pint formatting standards
- Every change must include corresponding tests
- Use Livewire for dynamic interactions instead of vanilla JavaScript
- Follow Laravel Boost guidelines for development patterns
- Database migrations should use `php artisan make:migration` command
- Always use type hints and return types in PHP code

---

## Documentation Resources

- Laravel Documentation: https://laravel.com/docs
- Livewire Documentation: https://livewire.laravel.com
- Flux UI Documentation: https://flux.livewire.com
- Tailwind CSS Documentation: https://tailwindcss.com
- Pest Documentation: https://pestphp.com
