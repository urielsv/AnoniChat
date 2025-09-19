# AnoniChat

Anonymous, secure, and ephemeral chat platform built with microservices architecture.

## Overview

AnoniChat provides privacy-first communication through temporary chat rooms with end-to-end encryption. The platform enables users to communicate without registration while maintaining security through client-side encryption and automatic data cleanup.

## Features

- Anonymous user sessions with optional temporary authentication
- Ephemeral and persistent chat rooms
- End-to-end encrypted messaging
- Secure file sharing with automatic expiration
- Real-time voice communication via WebRTC
- Self-contained deployment

## Architecture

The system implements a microservices architecture with six specialized services:

- **Identity Service** - Anonymous user management and session handling
- **Room Service** - Chat room creation and lifecycle management
- **Message Service** - Real-time messaging with E2E encryption
- **Media Service** - File upload and storage with S3 integration
- **Signaling Service** - WebRTC coordination for voice communication
- **Notification Service** - Real-time event distribution

## Technology Stack

- Node.js with TypeScript
- PostgreSQL for data persistence
- Redis for message queuing
- S3-compatible storage for media files
- Docker for containerization
- WebRTC for peer-to-peer communication

## Documentation

- [Domain-Driven Design](./docs/domain-driven-design.md) - System design and bounded contexts
- [Event Storming](./docs/event-storming.md) - Business process analysis
- [API Documentation](./docs/api-documentation.md) - Service interfaces

## Security

All user communication is encrypted end-to-end before transmission. The system maintains no logs of message content and automatically removes expired data. User identities remain anonymous throughout all interactions.

## License

MIT License - see [LICENSE](./LICENSE) file for details.
