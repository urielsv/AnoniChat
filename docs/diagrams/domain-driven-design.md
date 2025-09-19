# Domain-Driven Design

This document outlines the domain model and architectural boundaries for AnoniChat's microservices implementation.

## Bounded Contexts

### Identity & Access Context

Manages anonymous user sessions and temporary authentication.

**Core Responsibilities:**
- Generate unique anonymous user identifiers
- Validate session tokens and authentication
- Implement rate limiting per user session
- Handle session lifecycle and expiration

**Key Entities:**
- User: Anonymous participant with temporary identity
- Session: Time-limited authentication context
- Token: Cryptographic session identifier

### Room Management Context

Handles chat room creation, configuration, and lifecycle management.

**Core Responsibilities:**
- Create and configure chat rooms
- Generate unique room access codes
- Manage room metadata and user permissions
- Handle automatic cleanup of ephemeral rooms

**Key Entities:**
- Room: Chat space with specific configuration
- RoomCode: Unique identifier for room access
- Participant: User membership within a room

### Real-time Messaging Context

Processes encrypted messaging and real-time communication.

**Core Responsibilities:**
- Route end-to-end encrypted messages
- Maintain temporary message history
- Ensure message delivery and ordering
- Implement automatic message cleanup

**Key Entities:**
- Message: Encrypted communication unit
- Thread: Chronological message sequence
- EncryptionKey: Client-generated encryption material

### Media Storage Context

Manages file upload, storage, and secure sharing.

**Core Responsibilities:**
- Process file uploads to S3-compatible storage
- Generate temporary download URLs
- Validate file types and enforce size limits
- Clean up expired media assets

**Key Entities:**
- MediaAsset: Uploaded file with metadata
- UploadSession: Secure file transfer process
- TemporaryURL: Time-limited access link

### Voice Communication Context

Coordinates WebRTC-based peer-to-peer voice communication.

**Core Responsibilities:**
- Handle WebRTC signaling between peers
- Manage voice session state
- Coordinate connection establishment
- Provide fallback for failed connections

**Key Entities:**
- VoiceSession: WebRTC communication instance
- PeerConnection: Direct user-to-user link
- SignalingMessage: Connection coordination data

### Event Notification Context

Distributes real-time events and manages user presence.

**Core Responsibilities:**
- Manage WebSocket connections for real-time updates
- Distribute system events to relevant users
- Track user presence and connection state
- Coordinate cross-service notifications

**Key Entities:**
- NotificationChannel: Real-time communication pathway
- Event: System occurrence requiring user notification
- Presence: User connection and activity state

## Context Relationships

The following integration patterns define how bounded contexts interact:

### Synchronous Integration
- Room Management validates user sessions with Identity & Access
- Message Service checks room permissions via Room Management
- Media Service authenticates uploads through Identity & Access
- Voice Communication verifies room access via Room Management

### Asynchronous Integration
- All contexts publish domain events to Event Notification
- Room lifecycle events propagate to dependent services
- User session events trigger cleanup across contexts

## Domain Classification

**Core Domain:**
- Room Management: Unique ephemeral room functionality
- Real-time Messaging: Anonymous encrypted communication

**Supporting Domain:**
- Identity & Access: Anonymous authentication system
- Event Notification: Real-time user experience coordination

**Generic Domain:**
- Media Storage: Standard file upload and storage
- Voice Communication: WebRTC implementation

## Ubiquitous Language

### Cross-Context Terms

- **User** - Anonymous participant identified by temporary handle
- **Room** - Chat space for communication between users
- **Session** - Time-limited authentication period
- **Token** - Cryptographic identifier for session validation

### Identity & Access Context

- **Anonymous Identity** - Temporary user identification without personal data collection
- **Session Token** - Cryptographic proof of authenticated session
- **User Handle** - Unique display identifier (e.g., "User_A7X9")
- **Authentication Session** - Temporary access period with optional password

### Room Management Context

- **Quick Room** - Chat space destroyed when last user disconnects
- **Persistent Room** - Chat space that survives user disconnections
- **Room Code** - Unique alphanumeric identifier for room access
- **Room Owner** - User who created the room with administrative privileges
- **Room Capacity** - Maximum concurrent user limit

### Real-time Messaging Context

- **Encrypted Message** - Client-side encrypted communication payload
- **Message Thread** - Chronological sequence of room messages
- **Message Status** - Delivery confirmation state
- **E2E Encryption** - End-to-end encryption performed client-side

### Media Storage Context

- **Media Asset** - Uploaded file with associated metadata
- **Temporary URL** - Time-limited download link with automatic expiration
- **Upload Session** - Secure file transfer process with validation
- **Asset Metadata** - File properties including size, type, and hash

### Voice Communication Context

- **WebRTC Session** - Peer-to-peer voice connection instance
- **Signaling Message** - Connection coordination data for WebRTC setup
- **Voice Channel** - Audio communication pathway within room
- **Peer Connection** - Direct connection between two users

### Event Notification Context

- **Real-time Event** - System occurrence requiring immediate user notification
- **User Presence** - Current connection status and activity state
- **Notification Channel** - WebSocket connection for live updates
- **Event Subscription** - User registration for specific event types

## Context Map

The complete context map showing service boundaries and integration patterns is available in the [system architecture diagram](./diagrams/context-map.png).

## Integration Interfaces

Detailed API specifications and event schemas for service integration are documented in the [API Documentation](./api-documentation.md).
