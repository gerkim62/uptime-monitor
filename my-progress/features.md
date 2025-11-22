Uptime Monitor Implementation Plan
Goal Description
Build a web application to monitor website uptime. Users can add URLs, configure success/failure criteria (status codes), and receive email notifications when the status changes (Up <-> Down).

Proposed Changes
Project Setup
Initialize a new TanStack Start application.
Configure TailwindCSS and ShadcnUI.
Database Schema (Prisma)
User: For authentication (managed by Better-Auth).
Monitor:
id: UUID
name: String
url: String
userId: UUID (Foreign Key)
email: String (Notification email)
downStatus: String (Comma separated or JSON, default non-2xx)
upStatus: String (Comma separated or JSON, default 2xx)
notifyWhenDown: Boolean
notifyWhenUp: Boolean
checks: MonitorCheck[] (One-to-many relation)
MonitorCheck:
id: UUID
monitorId: UUID (Foreign Key)
status: Enum (UP, DOWN)
statusCode: Int
timestamp: DateTime (Used for ordering events)
Authentication
Integrate Better-Auth with the Prisma adapter.
Create auth routes and pages.
Core Features
Dashboard: List all monitors with current status.
Add/Edit Monitor: Form to input URL, email, and configuration.
Monitoring Service:
Server Functions: Use TanStack Start Server Functions for all backend logic.
Check Endpoint: Expose a public (or secured) endpoint that triggers the check logic for all monitors. This will be called by an external service (e.g., Cronitor).
Notification Service:
Use Nodemailer to send emails based on status changes.
Verification Plan
Automated Tests
Unit tests for the Server Functions.
Manual Verification
Create a monitor for a known working URL (google.com).
Create a monitor for a non-existent URL.
Verify email reception.
