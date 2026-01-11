# Altius Project Tracker - Complete Documentation

## Table of Contents

1. [Executive Summary](#executive-summary)
2. [System Overview](#system-overview)
3. [Technology Stack](#technology-stack)
4. [User Roles & Permissions](#user-roles--permissions)
5. [Core Modules](#core-modules)
6. [AI Features](#ai-features)
7. [Integrations](#integrations)
8. [Database Architecture](#database-architecture)
9. [API Documentation](#api-documentation)
10. [Security & Access Control](#security--access-control)
11. [Deployment Guide](#deployment-guide)
12. [User Guide](#user-guide)

---

## 1. Executive Summary

Altius Project Tracker is an enterprise-grade project management system designed for software development teams. It combines traditional project management with AI-powered insights, comprehensive time tracking, and advanced permission management.

### Key Highlights

- **30+ Database Entities** managing complex project relationships
- **150+ REST API Endpoints** for complete functionality
- **5 Distinct User Roles** with granular permission control
- **AI-Powered Features** for estimation, summarization, and productivity analysis
- **Real-time Collaboration** via WebSocket integration
- **Comprehensive Analytics** with visual dashboards
- **Enterprise Security** with RBAC, ABAC, and GBAC

### Target Users

- Software Development Teams
- Project Managers
- Product Owners
- Clients/Requestors
- Development Leads

---

## 2. System Overview

### Architecture

```
┌─────────────────────────────────────────────┐
│           Frontend (React + TypeScript)      │
│  - 21 Main Pages                            │
│  - 90+ Components                           │
│  - Real-time Updates (Socket.IO)            │
└──────────────┬──────────────────────────────┘
               │ REST API / WebSocket
┌──────────────┴──────────────────────────────┐
│         Backend (Node.js + Express)         │
│  - 22 Controllers                           │
│  - 19+ Services                             │
│  - JWT Authentication                       │
│  - AI Integration (OpenAI)                  │
└──────────────┬──────────────────────────────┘
               │ Prisma ORM
┌──────────────┴──────────────────────────────┐
│           Database (MySQL 8.0)              │
│  - 35+ Models                               │
│  - Complex Relationships                    │
│  - Audit Logging                            │
└─────────────────────────────────────────────┘

External Integrations:
├── OpenAI (GPT-4) for AI Features
├── AWS S3 for File Storage
├── SMTP for Email Notifications
├── Slack for Team Communication
└── GitHub/GitLab for Repository Integration
```

### Key Features Summary

| Category | Features |
|----------|----------|
| **Project Management** | Projects, Epics, Tasks, Subtasks, Requirements, Change Requests |
| **Time Tracking** | Start/Stop Timers, Time Logs, Productivity Analysis |
| **Documentation** | Rich-text Documents, Version Control, Folder Hierarchy, Sharing |
| **Collaboration** | Comments, @Mentions, Notifications, Real-time Updates |
| **Analytics** | Dashboards, Charts, Reports, Productivity Insights |
| **AI Features** | LOE Estimation, Task Summarization, Q&A, Productivity Analysis |
| **Automation** | Rules Engine, Webhooks, Scheduled Jobs |
| **Security** | RBAC, ABAC, GBAC, Audit Logs, Document Permissions |

---

## 3. Technology Stack

### Frontend Technologies

#### Core Framework
- **React 18.3.1** - Modern UI library with hooks
- **TypeScript 5.8** - Type-safe development
- **Vite 5.4** - Lightning-fast build tool

#### UI & Styling
- **Tailwind CSS 3.4** - Utility-first CSS framework
- **Shadcn/ui** - High-quality React component library
- **Radix UI** - Accessible component primitives
- **Framer Motion 12.23** - Animation library

#### State & Data Management
- **React Router 6.30** - Client-side routing
- **Axios 1.13** - HTTP client
- **React Hook Form 7.61** - Form management
- **Zod** - Schema validation

#### Rich Content Editing
- **TipTap 3.11** - Rich text editor (ProseMirror-based)
- **Excalidraw 0.18** - Whiteboard diagramming
- **Draw.io Editor** - Structured diagramming

#### Data Visualization
- **Recharts 2.15** - Composable charting library
  - Bar Charts
  - Pie Charts
  - Line Charts
  - Area Charts

#### Additional Libraries
- **date-fns 3.6** - Date manipulation
- **@dnd-kit** - Drag and drop
- **Socket.IO Client** - Real-time communication
- **XLSX** - Excel export
- **Lucide React 0.462** - Icon library
- **Sonner 1.7** - Toast notifications

### Backend Technologies

#### Core Framework
- **Node.js 20+** - JavaScript runtime
- **Express.js 4.21** - Web application framework
- **TypeScript 5.7** - Type-safe backend development

#### Database
- **MySQL 8.0** - Relational database
- **Prisma 5.22** - Type-safe ORM
  - Schema management
  - Migrations
  - Type generation

#### Authentication & Security
- **JWT (jsonwebtoken 9.0)** - Token-based auth
- **Bcryptjs 2.4** - Password hashing
- **Helmet 8.0** - Security headers
- **CORS 2.8** - Cross-origin resource sharing
- **express-rate-limit 7.4** - API rate limiting

#### Real-time & Communication
- **Socket.IO 4.8** - WebSocket communication
- **Nodemailer 6.9** - Email sending (SMTP)

#### AI & Machine Learning
- **OpenAI 4.104** - GPT-4 integration
  - Task summarization
  - LOE estimation
  - Productivity analysis
  - Q&A generation

#### Cloud & Storage
- **AWS SDK 3.962** - S3 file storage
- **Sharp 0.34** - Image optimization

#### Utilities
- **node-cron 3.0** - Scheduled jobs (EOD reports)
- **Winston 3.19** - Logging
- **ExcelJS 4.4** - Excel generation
- **express-validator 7.2** - Input validation

### DevOps & Infrastructure

- **Docker** - Containerization
- **Docker Compose** - Multi-container orchestration
- **PM2** - Process management
- **Nginx** - Reverse proxy
- **Git** - Version control

---

## 4. User Roles & Permissions

### Role Hierarchy

```
Admin (Full System Control)
  ├── Manager (Full Project Control)
  │   ├── Project Lead (Project-Specific Control)
  │   │   ├── Developer (Task Execution)
  │   │   └── Requestor (Client Access)
```

### Detailed Role Permissions

#### 1. Admin
**Purpose**: System administrators with complete control

**Capabilities**:
- ✅ Create, edit, delete all projects
- ✅ Manage all users (create, edit, delete, assign roles)
- ✅ View all tasks, documents, analytics across all projects
- ✅ Approve/reject LOE estimations
- ✅ Access system-wide settings
- ✅ Manage integrations and webhooks
- ✅ Create and manage user groups
- ✅ View all permission audit logs
- ✅ Delete completed tasks
- ✅ Access advanced features

**RBAC Permissions**:
```typescript
- ALL PERMISSIONS (Full Access)
```

#### 2. Manager
**Purpose**: Project managers overseeing multiple projects

**Capabilities**:
- ✅ Create projects
- ✅ Edit assigned projects
- ✅ Manage project members and roles
- ✅ Create, edit, delete, assign tasks
- ✅ Approve/reject LOE estimations
- ✅ View all projects and tasks
- ✅ Access analytics and reports
- ✅ Generate and send EOD reports
- ✅ Manage notifications
- ✅ View and manage groups
- ✅ View permission logs
- ❌ Delete projects (Admin only)
- ❌ Delete users (Admin only)

**RBAC Permissions**:
```typescript
- USER_VIEW, USER_EDIT
- PROJECT_VIEW, PROJECT_VIEW_ALL, PROJECT_CREATE, PROJECT_EDIT
- PROJECT_MANAGE_MEMBERS
- TASK_VIEW, TASK_VIEW_ALL, TASK_CREATE, TASK_EDIT
- TASK_DELETE, TASK_ASSIGN
- DOCUMENT_VIEW, DOCUMENT_VIEW_ALL, DOCUMENT_CREATE
- DOCUMENT_EDIT, DOCUMENT_DELETE, DOCUMENT_SHARE
- REQUIREMENT_VIEW, REQUIREMENT_CREATE, REQUIREMENT_EDIT
- REQUIREMENT_DELETE, REQUIREMENT_APPROVE
- LOE_VIEW, LOE_CREATE, LOE_EDIT, LOE_APPROVE
- ANALYTICS_VIEW, REPORTS_VIEW, REPORTS_EXPORT
```

#### 3. Project Lead
**Purpose**: Team leads managing specific projects

**Capabilities**:
- ✅ Edit assigned projects
- ✅ Manage project members (for assigned projects)
- ✅ Create, edit, delete tasks in assigned projects
- ✅ Assign tasks to team members
- ✅ Track time on tasks
- ✅ Create and share documents
- ✅ View project analytics
- ✅ Manage project settings (components, versions, automation)
- ✅ Create/manage groups
- ❌ Create new projects
- ❌ View projects they're not assigned to
- ❌ Approve LOE estimations

**RBAC Permissions**:
```typescript
- USER_VIEW
- PROJECT_VIEW, PROJECT_EDIT, PROJECT_MANAGE_MEMBERS
- TASK_VIEW, TASK_CREATE, TASK_EDIT, TASK_DELETE, TASK_ASSIGN
- DOCUMENT_VIEW, DOCUMENT_CREATE, DOCUMENT_EDIT, DOCUMENT_SHARE
- REQUIREMENT_VIEW, REQUIREMENT_CREATE, REQUIREMENT_EDIT
- REQUIREMENT_APPROVE
- LOE_VIEW, LOE_CREATE, LOE_EDIT
- ANALYTICS_VIEW, REPORTS_VIEW
```

#### 4. Developer
**Purpose**: Individual contributors executing tasks

**Capabilities**:
- ✅ View assigned tasks
- ✅ Update status on assigned tasks
- ✅ Add comments and attachments
- ✅ Track time via timers
- ✅ Create and manage documents
- ✅ Ask questions in Q&A
- ✅ View project information
- ✅ View assigned projects
- ❌ Modify other users' tasks (unless authorized)
- ❌ Create tasks (Project Lead/Manager only)
- ❌ Assign tasks to others

**RBAC Permissions**:
```typescript
- USER_VIEW
- PROJECT_VIEW
- TASK_VIEW, TASK_EDIT (assigned tasks only)
- DOCUMENT_VIEW, DOCUMENT_CREATE, DOCUMENT_EDIT
- REQUIREMENT_VIEW
- LOE_VIEW
- ANALYTICS_VIEW
```

#### 5. Requestor
**Purpose**: External clients submitting requirements

**Capabilities**:
- ✅ Create requirements for projects
- ✅ Create change requests
- ✅ View own requirements and change requests
- ✅ View approved requirements status
- ✅ View tasks linked to their requirements
- ✅ Reopen tasks (with project membership)
- ✅ View specific projects they have access to
- ❌ Create tasks directly
- ❌ Access developer/team features
- ❌ View time tracking
- ❌ Access analytics

**RBAC Permissions**:
```typescript
- USER_VIEW
- PROJECT_VIEW
- TASK_VIEW, TASK_EDIT (reopen only)
- DOCUMENT_VIEW, DOCUMENT_CREATE
- REQUIREMENT_VIEW, REQUIREMENT_CREATE, REQUIREMENT_EDIT
- LOE_VIEW
```

### Permission Models

#### RBAC (Role-Based Access Control)
- Base permissions assigned by user role
- System-wide role definitions
- Configured in `backend/src/config/permissions.ts`

#### ABAC (Attribute-Based Access Control)
- Context-aware permission checks
- Evaluates:
  - User attributes (role, ID)
  - Resource attributes (status, ownership)
  - Context attributes (project, assignment)
- Examples:
  - Developers can edit only assigned tasks
  - Requestors can reopen tasks in their projects
  - Cannot edit archived project tasks

#### GBAC (Group-Based Access Control)
- Group-level permission assignment
- Permissions inherited by group members
- Useful for cross-functional teams
- Examples:
  - "Frontend Team" group with document access
  - "QA Team" group with testing permissions

### Permission Hierarchy

```
Admin
  └── Full Access to Everything

Manager
  └── RBAC Permissions
      └── GBAC Group Permissions
          └── ABAC Context Check

Project Lead / Developer / Requestor
  └── RBAC Permissions
      └── GBAC Group Permissions
          └── ABAC Context Check
              └── Resource Ownership Check
```

---

## 5. Core Modules

### 5.1 Project Management

#### Projects

**Purpose**: Container for all project-related work

**Features**:
- Project creation with name, code, description
- Project avatar/logo
- Status workflow tracking
- Project lead assignment
- Member management
- Project settings and configuration

**Project Status Workflow**:
```
Requirement Gathering
  ↓
In Review
  ↓
LOE Pending
  ↓
LOE Approved
  ↓
Active
  ↓
[On Hold] (optional)
  ↓
Completed / Cancelled
```

**Key Fields**:
- Name, Code, Description
- Lead (Project Lead user)
- Status
- Created Date, Updated Date
- Avatar URL
- Settings (JSON configuration)

**API Endpoints**:
```
GET    /api/projects              - List projects
POST   /api/projects              - Create project
GET    /api/projects/:id          - Get project details
PATCH  /api/projects/:id          - Update project
DELETE /api/projects/:id          - Delete project
GET    /api/projects/:id/members  - Get project members
POST   /api/projects/:id/members  - Add member
DELETE /api/projects/:id/members/:userId - Remove member
```

#### Tasks

**Purpose**: Individual work items with full lifecycle management

**Features**:
- Hierarchical structure (Epics → Tasks → Subtasks)
- Status tracking with customizable workflows
- Priority levels (Low, Medium, High, Critical)
- Time estimation and tracking
- Rich-text descriptions
- Comments and attachments
- @Mentions in comments
- AI-powered summarization
- Q&A system
- Issue linking (relationships between tasks)
- Tags and labels
- Custom fields

**Task Types**:
- Story
- Task
- Bug
- Epic
- Subtask
- Spike
- (Customizable via Work Types)

**Task Status** (Default):
- To Do
- In Progress
- In Review
- Under Review
- Done
- Blocked
- (Customizable per project)

**Key Fields**:
- Title, Description (rich text)
- Task Key (auto-generated: PROJ-123)
- Type, Status, Priority
- Assignee, Reporter
- Epic ID, Parent Task ID
- Component ID, Version ID
- Estimated Hours, Due Date
- Custom Fields (dynamic)

**API Endpoints**:
```
GET    /api/tasks                 - List tasks
POST   /api/tasks                 - Create task
GET    /api/tasks/:id             - Get task details
PATCH  /api/tasks/:id             - Update task
DELETE /api/tasks/:id             - Delete task
POST   /api/tasks/:id/comments    - Add comment
GET    /api/tasks/:id/comments    - Get comments
POST   /api/tasks/:id/time-logs   - Log time
GET    /api/tasks/:id/time-logs   - Get time logs
POST   /api/tasks/:id/summarize   - AI summarization
POST   /api/tasks/:id/qa          - Ask Q&A question
POST   /api/tasks/:id/attachments - Upload attachment
```

#### Epics

**Purpose**: Large features containing multiple related tasks

**Features**:
- Group related tasks
- Track epic progress
- Epic-level status
- Hierarchical task organization
- Progress visualization

**API Endpoints**:
```
GET    /api/epics                 - List epics
POST   /api/epics                 - Create epic
GET    /api/epics/:id             - Get epic details
PATCH  /api/epics/:id             - Update epic
DELETE /api/epics/:id             - Delete epic
GET    /api/epics/:id/tasks       - Get epic tasks
```

#### Requirements

**Purpose**: Client requirements with LOE estimation workflow

**Features**:
- Requirement submission by requestors
- Rich-text descriptions
- LOE estimation (AI or manual)
- Approval workflow
- Link to created tasks
- Journey timeline visualization

**Requirement Workflow**:
```
Created
  ↓
LOE Pending
  ↓
[AI Estimation]
  ↓
LOE Under Review
  ↓
LOE Approved / Rejected
  ↓
Task Created
  ↓
In Progress
  ↓
Done
```

**API Endpoints**:
```
GET    /api/projects/:projectId/requirements     - List requirements
POST   /api/projects/:projectId/requirements     - Create requirement
GET    /api/projects/:projectId/requirements/:id - Get requirement
PATCH  /api/projects/:projectId/requirements/:id - Update requirement
DELETE /api/projects/:projectId/requirements/:id - Delete requirement
POST   /api/projects/:projectId/requirements/:id/estimate-loe - AI LOE estimation
POST   /api/projects/:projectId/requirements/:id/approve-loe  - Approve LOE
POST   /api/projects/:projectId/requirements/:id/reject-loe   - Reject LOE
```

#### Change Requests

**Purpose**: Scope changes with approval workflow

**Features**:
- Change request creation by requestors or team
- Description of changes
- Impact analysis
- LOE estimation for changes
- Manager approval workflow
- Link to related tasks

**Change Request Workflow**:
```
Created
  ↓
LOE Pending
  ↓
Manager Review
  ↓
Approved / Rejected
  ↓
[If Approved] Task Created
```

**API Endpoints**:
```
GET    /api/change-requests           - List change requests
POST   /api/change-requests           - Create change request
GET    /api/change-requests/:id       - Get details
PATCH  /api/change-requests/:id       - Update
DELETE /api/change-requests/:id       - Delete
POST   /api/change-requests/:id/approve - Approve
POST   /api/change-requests/:id/reject  - Reject
```

---

### 5.2 Time Tracking

#### Time Logs

**Purpose**: Track time spent on tasks

**Features**:
- Manual time entry
- Start/Stop/Pause timers
- Only one active timer per user
- Time log history with notes
- Billable/Non-billable marking
- Time aggregation by project/user
- Export to Excel

**Timer States**:
- Inactive
- Running
- Paused

**Key Fields**:
- User ID, Task ID
- Start Time, End Time
- Duration (in seconds)
- Notes
- Billing Status

**API Endpoints**:
```
POST   /api/tasks/:taskId/time-logs        - Create time log
GET    /api/tasks/:taskId/time-logs        - Get time logs
GET    /api/time-tracking                  - Get all time logs
GET    /api/time-tracking/active           - Get active timer
POST   /api/time-tracking/:id/start        - Start timer
POST   /api/time-tracking/:id/stop         - Stop timer
POST   /api/time-tracking/:id/pause        - Pause timer
GET    /api/time-tracking/user/:userId     - User time logs
GET    /api/time-tracking/project/:projectId - Project time logs
```

#### Productivity Analysis

**Purpose**: AI-powered productivity insights

**Features**:
- Daily/weekly/monthly productivity metrics
- Task completion rate analysis
- Time distribution analysis (early morning, working hours, after hours)
- AI-generated insights on strengths and bottlenecks
- Recommendations for improvement
- Confidence scoring

**Metrics Analyzed**:
- Tasks completed
- Estimated vs actual hours
- Working hours distribution
- Overdue task count
- Average task completion time
- Focus time vs interruption time

---

### 5.3 Documentation

#### Documents

**Purpose**: Rich-text documentation with collaboration

**Features**:
- Rich-text editing (TipTap)
- Version history and rollback
- Document sharing with permissions
- Folder organization
- Search and filtering
- Document linking to tasks
- Export to PDF/Word
- Collaborative editing

**Editors Available**:
- Rich Text Editor (TipTap)
- Whiteboard (Excalidraw)
- Diagrams (Draw.io)

**Key Fields**:
- Title, Content (rich text)
- Folder ID
- Owner ID
- Created/Updated timestamps
- Version number
- Is Public flag

**API Endpoints**:
```
GET    /api/documentation               - List documents
POST   /api/documentation               - Create document
GET    /api/documentation/:id           - Get document
PATCH  /api/documentation/:id           - Update document
DELETE /api/documentation/:id           - Delete document
GET    /api/documentation/:id/versions  - Get versions
POST   /api/documentation/:id/share     - Create share link
GET    /api/documentation/shared/:token - Access shared doc
```

#### Folders

**Purpose**: Hierarchical document organization

**Features**:
- Nested folder structure
- Folder permissions
- Folder sharing
- Move documents between folders
- Folder breadcrumb navigation

**API Endpoints**:
```
GET    /api/folders           - List folders
POST   /api/folders           - Create folder
GET    /api/folders/:id       - Get folder
PATCH  /api/folders/:id       - Update folder
DELETE /api/folders/:id       - Delete folder
POST   /api/folders/:id/share - Share folder
```

#### Document Permissions

**Permission Levels**:
- **Owner**: Full control (edit, delete, share)
- **Editor**: Can edit and view
- **Viewer**: Read-only access
- **No Access**: Cannot view

**Features**:
- User-specific permissions
- Group-based permissions
- Public sharing with tokens
- Password-protected shares
- Expiration dates for shares
- Permission inheritance from folders

---

### 5.4 Collaboration

#### Comments

**Purpose**: Task discussions and updates

**Features**:
- Rich-text formatting
- @Mentions (notify users)
- Comment threading
- Edit history
- Attachments
- Real-time updates

**API Endpoints**:
```
POST   /api/tasks/:taskId/comments     - Add comment
GET    /api/tasks/:taskId/comments     - Get comments
PATCH  /api/tasks/:taskId/comments/:id - Edit comment
DELETE /api/tasks/:taskId/comments/:id - Delete comment
```

#### Notifications

**Purpose**: Keep users informed of updates

**Types**:
- Task assigned to you
- Mentioned in comment
- Task status changed
- LOE approved/rejected
- Project membership added
- Change request status updated
- Document shared with you

**Delivery Channels**:
- In-app notifications
- Email notifications
- Real-time via Socket.IO

**API Endpoints**:
```
GET    /api/notifications              - List notifications
GET    /api/notifications/unread-count - Get unread count
PATCH  /api/notifications/:id/read     - Mark as read
PATCH  /api/notifications/read-all     - Mark all as read
DELETE /api/notifications/:id          - Delete notification
```

#### Real-time Updates

**Purpose**: Live updates without page refresh

**Technologies**:
- Socket.IO for WebSocket communication
- Event-based architecture

**Events**:
- `notification` - New notification
- `taskUpdated` - Task changed
- `commentAdded` - New comment
- `projectUpdated` - Project changed
- `timerStarted` - Timer activity
- `boardUpdated` - Board changes

---

### 5.5 Analytics & Reporting

#### Analytics Dashboard

**Purpose**: Visual insights into project metrics

**Features**:
- Task status distribution (pie chart)
- Task completion over time (line chart)
- Time logged by project (bar chart)
- Billing analysis (billable vs non-billable)
- User productivity comparison
- Overdue task tracking
- Sprint burndown charts

**Chart Types**:
- Bar Charts
- Pie Charts
- Line Charts
- Area Charts

**API Endpoints**:
```
GET /api/analytics/tasks-by-status      - Task distribution
GET /api/analytics/completion-over-time - Completion trends
GET /api/analytics/time-by-project      - Time distribution
GET /api/analytics/billing-analysis     - Billing metrics
GET /api/analytics/user-productivity    - User metrics
```

#### EOD Reports

**Purpose**: Automated daily work summaries

**Features**:
- Automated generation at 21:00 IST (via cron)
- Email delivery to project leads and managers
- CSV attachment with task details
- Work summary (tasks completed, in progress)
- Time logged summary
- Pending items
- Manual report generation

**Report Contents**:
- Date range
- User name
- Tasks worked on (with time logged)
- Total time logged
- Tasks completed
- Tasks in progress
- Blockers/Issues

**API Endpoints**:
```
POST /api/reports/eod/generate          - Generate report
POST /api/reports/eod/send              - Send via email
GET  /api/reports/eod                   - List reports
GET  /api/reports/eod/:id               - Get report details
```

---

### 5.6 Configuration

#### Board Configuration

**Purpose**: Customize Kanban board behavior

**Features**:
- Custom column definitions
- Column order
- WIP (Work In Progress) limits
- Swimlanes (by assignee, priority, epic)
- Quick filters
- Card cover settings
- Default assignees per column

**API Endpoints**:
```
GET   /api/board/projects/:projectId/config  - Get config
PATCH /api/board/projects/:projectId/config  - Update config
GET   /api/board/projects/:projectId/board   - Get board with tasks
```

#### Work Types

**Purpose**: Define task types and workflows

**Features**:
- Custom task types
- Type-specific icons
- Default status for each type
- Status transitions
- Required fields by type

**Examples**:
- Story
- Bug
- Task
- Epic
- Spike
- Research

#### Components

**Purpose**: Organize tasks by system component

**Features**:
- Component definitions (Frontend, Backend, Database, etc.)
- Component lead assignment
- Filter tasks by component
- Component-level reporting

**API Endpoints**:
```
GET   /api/projects/:projectId/components    - List components
POST  /api/projects/:projectId/components    - Create component
PATCH /api/projects/:projectId/components/:id - Update component
DELETE /api/projects/:projectId/components/:id - Delete component
```

#### Versions

**Purpose**: Track releases and sprints

**Features**:
- Version definitions (v1.0, Sprint 1, etc.)
- Release dates
- Version status (Unreleased, Released, Archived)
- Filter tasks by version
- Version-level reporting

**API Endpoints**:
```
GET   /api/projects/:projectId/versions      - List versions
POST  /api/projects/:projectId/versions      - Create version
PATCH /api/projects/:projectId/versions/:id  - Update version
DELETE /api/projects/:projectId/versions/:id - Delete version
```

#### Custom Fields

**Purpose**: Extend task attributes dynamically

**Features**:
- Field type definitions:
  - Text
  - Number
  - Date
  - Select (dropdown)
  - Multi-select
  - User picker
- Required vs optional fields
- Default values
- Field ordering

**API Endpoints**:
```
GET   /api/projects/:projectId/fields     - List fields
POST  /api/projects/:projectId/fields     - Create field
PATCH /api/projects/:projectId/fields/:id - Update field
DELETE /api/projects/:projectId/fields/:id - Delete field
```

#### Automation Rules

**Purpose**: Trigger-based task automation

**Features**:
- Trigger types:
  - Task created
  - Status changed
  - Assignee changed
  - Due date approaching
  - Comment added
- Actions:
  - Send notification
  - Update field
  - Assign task
  - Add comment
  - Send webhook
  - Send email
- Condition matching

**Example Rules**:
- When status changes to "In Review" → Assign to QA Lead
- When task is created → Add default labels
- When task is overdue → Notify assignee
- When high priority task created → Notify manager

**API Endpoints**:
```
GET   /api/projects/:projectId/automation-rules     - List rules
POST  /api/projects/:projectId/automation-rules     - Create rule
PATCH /api/projects/:projectId/automation-rules/:id - Update rule
DELETE /api/projects/:projectId/automation-rules/:id - Delete rule
GET   /api/projects/:projectId/automation-rules/:id/logs - Get execution logs
```

---

## 6. AI Features

### 6.1 LOE Estimation

**Purpose**: AI-powered effort estimation for requirements

**Technology**: OpenAI GPT-4o-mini

**Process**:
1. User submits requirement with description
2. System sends prompt to OpenAI API
3. AI analyzes:
   - Requirement complexity
   - Technology stack needed
   - Integration requirements
   - Testing needs
   - Potential risks
4. Returns estimated hours with:
   - Low, Medium, High estimates
   - Confidence score (0-100%)
   - Breakdown by task type
   - Risk factors
   - Assumptions

**Prompt Template**:
```
You are an expert software project estimator. Analyze this requirement
and provide an LOE (Level of Effort) estimation in hours.

Requirement: {requirement_description}
Project Context: {project_info}

Provide estimation as JSON:
{
  "estimated_hours_low": number,
  "estimated_hours_medium": number,
  "estimated_hours_high": number,
  "confidence": number (0-100),
  "breakdown": {
    "development": hours,
    "testing": hours,
    "review": hours
  },
  "assumptions": string[],
  "risks": string[]
}
```

**API Endpoint**:
```
POST /api/projects/:projectId/requirements/:id/estimate-loe
```

### 6.2 Task Summarization

**Purpose**: AI-generated summary of task progress

**Technology**: OpenAI GPT-4

**Process**:
1. Collects task data:
   - Comments
   - Time logs
   - Status changes
   - Attachments
2. Sends to GPT-4 for analysis
3. Returns summary with:
   - Current status overview
   - Work completed
   - Blockers/Issues
   - Next steps
   - Key discussions

**Prompt Template**:
```
Summarize this task's progress based on the following information:

Task: {task_title}
Description: {task_description}
Status: {current_status}

Comments:
{comments_list}

Time Logs:
{time_logs_list}

Provide a concise summary including:
1. What has been completed
2. Current blockers or issues
3. Next steps
4. Key decisions made
```

**API Endpoint**:
```
POST /api/tasks/:id/summarize
```

### 6.3 Productivity Analysis

**Purpose**: AI insights on individual/team productivity

**Technology**: OpenAI GPT-4

**Process**:
1. Collects productivity metrics:
   - Tasks completed (last 30 days)
   - Estimated vs actual hours
   - Working hours distribution
   - Overdue tasks
   - Completion rate
2. Sends to GPT-4 for analysis
3. Returns insights:
   - Strengths (what's going well)
   - Bottlenecks (where issues occur)
   - Trends (improving/declining)
   - Recommendations
   - Confidence score

**Metrics Analyzed**:
```json
{
  "completedTasks": 15,
  "estimationAccuracy": 85,
  "weeklyCompletionRate": 12,
  "overdueCount": 2,
  "avgTaskDuration": "4.5 hours",
  "workingHoursDistribution": {
    "earlyMorning": "5%",
    "workingHours": "80%",
    "afterHours": "15%"
  }
}
```

**Insights Example**:
```json
{
  "strengths": [
    "Consistently high task completion rate",
    "Good estimation accuracy (85%)",
    "Strong focus during working hours"
  ],
  "bottlenecks": [
    "Occasional overdue tasks (2 this week)",
    "Some after-hours work indicating capacity issues"
  ],
  "recommendations": [
    "Consider breaking down complex tasks",
    "Better time allocation for testing phases",
    "Delegate documentation tasks"
  ],
  "confidence": 92
}
```

**API Endpoint**:
```
GET /api/analytics/productivity/:userId
```

### 6.4 Ticket Q&A

**Purpose**: Answer questions about task details

**Technology**: OpenAI GPT-4

**Process**:
1. User asks question about task
2. System provides context:
   - Task description
   - Comments
   - Linked documents
   - Related tasks
3. GPT-4 generates answer
4. Answer stored for future reference

**Example Q&A**:
```
Q: What is the current blocker for this task?
A: Based on the comments, the task is blocked waiting for API
   documentation from the backend team. John mentioned on Jan 5th
   that the endpoints are ready but docs are pending.

Q: How long did similar tasks take?
A: Looking at related tasks in this epic, similar features took
   an average of 8-12 hours including testing.
```

**API Endpoint**:
```
POST /api/tasks/:id/qa
Body: { "question": "string" }
```

---

## 7. Integrations

### 7.1 Google OAuth

**Purpose**: Single sign-on with Google accounts

**Features**:
- Sign in with Google button
- Automatic user creation
- Email verification via Google
- Profile picture sync

**Configuration**:
```env
GOOGLE_CLIENT_ID=your_client_id
GOOGLE_CLIENT_SECRET=your_secret
```

**Flow**:
1. User clicks "Sign in with Google"
2. Redirects to Google OAuth
3. User grants permission
4. Google returns OAuth token
5. Backend verifies token
6. Creates/updates user
7. Issues JWT token

### 7.2 Slack Integration

**Purpose**: Send project notifications to Slack channels

**Features**:
- Project-specific Slack webhooks
- Notification types:
  - Task created/updated
  - LOE approved
  - Change request approved
  - Project milestone reached
- Customizable message format

**Configuration**:
```json
{
  "enabled": true,
  "webhook_url": "https://hooks.slack.com/services/...",
  "events": ["task_created", "loe_approved"]
}
```

**Example Message**:
```
🎉 Task Created: PROJ-123
Title: Implement user authentication
Assignee: @john.doe
Priority: High
Link: https://tracker.example.com/tasks/PROJ-123
```

### 7.3 GitHub/GitLab Integration

**Purpose**: Link commits and pull requests to tasks

**Features**:
- Webhook integration
- Commit message parsing
- PR linking to tasks
- Automatic task status updates
- Code review tracking

**Commit Message Format**:
```
feat: Implement user authentication [PROJ-123]

This commit adds JWT-based authentication
```

**Webhook Events**:
- Push events
- Pull request events
- Issue events

**Configuration**:
```json
{
  "type": "github",
  "webhook_url": "https://api.tracker.com/webhooks/github",
  "secret": "webhook_secret",
  "events": ["push", "pull_request"]
}
```

### 7.4 Email (SMTP)

**Purpose**: Send email notifications

**Features**:
- SMTP configuration
- Email templates
- Notification types:
  - Task assignments
  - EOD reports
  - Password resets
  - LOE approvals
  - Project invitations
- HTML email formatting
- Attachment support

**Configuration**:
```env
SMTP_HOST=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASS=your_app_password
SMTP_FROM=Altius Tracker <noreply@tracker.com>
```

### 7.5 AWS S3

**Purpose**: Cloud file storage

**Features**:
- Document uploads
- Task attachments
- Profile pictures
- Backup storage
- Presigned URLs for secure access

**Configuration**:
```env
AWS_REGION=us-east-1
AWS_ACCESS_KEY_ID=your_key
AWS_SECRET_ACCESS_KEY=your_secret
AWS_S3_BUCKET=altius-tracker-files
```

**Supported File Types**:
- Documents: PDF, DOC, DOCX, TXT
- Images: PNG, JPG, GIF, WebP
- Archives: ZIP, RAR
- Code: JSON, XML, CSV

---

## 8. Database Architecture

### 8.1 Entity Relationship Diagram

```
User ───< ProjectMember >─── Project
 │                              │
 │                              ├──< Task
 │                              │    │
 │                              │    ├──< Comment
 │                              │    ├──< TimeLog
 │                              │    ├──< Attachment
 │                              │    ├──< TaskTag
 │                              │    ├──< IssueLink
 │                              │    └──< TicketQA
 │                              │
 │                              ├──< Requirement
 │                              │    └──< LOEEstimation
 │                              │
 │                              ├──< ChangeRequest
 │                              │
 │                              ├──< Component
 │                              ├──< Version
 │                              ├──< WorkType
 │                              └──< AutomationRule
 │
 ├──< Document
 │    ├──< DocumentVersion
 │    └──< DocumentPermission
 │
 ├──< Folder
 │    └──< FolderPermission
 │
 ├──< Group
 │    ├──< GroupMember
 │    └──< GroupPermission
 │
 ├──< Notification
 └──< ProductivityAnalysis
```

### 8.2 Key Tables

#### users
```sql
id               VARCHAR(36) PRIMARY KEY
email            VARCHAR(255) UNIQUE NOT NULL
password_hash    VARCHAR(255)
name             VARCHAR(255)
role             ENUM('admin', 'manager', 'project_lead',
                      'developer', 'requestor')
profile_picture  VARCHAR(500)
is_active        BOOLEAN DEFAULT true
created_at       TIMESTAMP
updated_at       TIMESTAMP
```

#### projects
```sql
id               VARCHAR(36) PRIMARY KEY
name             VARCHAR(255) NOT NULL
code             VARCHAR(10) UNIQUE
description      TEXT
status           ENUM('Requirement Gathering', 'In Review',
                      'LOE Pending', 'LOE Approved', 'Active',
                      'On Hold', 'Completed', 'Cancelled')
lead_id          VARCHAR(36) FOREIGN KEY → users(id)
avatar_url       VARCHAR(500)
created_at       TIMESTAMP
project_settings JSON
```

#### tasks
```sql
id               VARCHAR(36) PRIMARY KEY
task_key         VARCHAR(20) UNIQUE (e.g., PROJ-123)
title            VARCHAR(255) NOT NULL
description      TEXT
type             VARCHAR(50)
status           VARCHAR(50)
priority         ENUM('Low', 'Medium', 'High', 'Critical')
project_id       VARCHAR(36) FOREIGN KEY → projects(id)
assignee_id      VARCHAR(36) FOREIGN KEY → users(id)
reporter_id      VARCHAR(36) FOREIGN KEY → users(id)
epic_id          VARCHAR(36) FOREIGN KEY → tasks(id)
parent_task_id   VARCHAR(36) FOREIGN KEY → tasks(id)
component_id     VARCHAR(36) FOREIGN KEY → components(id)
version_id       VARCHAR(36) FOREIGN KEY → versions(id)
requirement_id   VARCHAR(36) FOREIGN KEY → requirements(id)
estimated_hours  DECIMAL(10,2)
due_date         TIMESTAMP
custom_fields    JSON
created_at       TIMESTAMP
updated_at       TIMESTAMP
```

#### comments
```sql
id               VARCHAR(36) PRIMARY KEY
task_id          VARCHAR(36) FOREIGN KEY → tasks(id)
user_id          VARCHAR(36) FOREIGN KEY → users(id)
content          TEXT NOT NULL
mentions         JSON (array of user IDs)
created_at       TIMESTAMP
updated_at       TIMESTAMP
```

#### time_logs
```sql
id               VARCHAR(36) PRIMARY KEY
task_id          VARCHAR(36) FOREIGN KEY → tasks(id)
user_id          VARCHAR(36) FOREIGN KEY → users(id)
start_time       TIMESTAMP NOT NULL
end_time         TIMESTAMP
duration_seconds INT
notes            TEXT
billing_status   ENUM('Billable', 'Non-Billable')
created_at       TIMESTAMP
```

#### documents
```sql
id               VARCHAR(36) PRIMARY KEY
title            VARCHAR(255) NOT NULL
content          TEXT
folder_id        VARCHAR(36) FOREIGN KEY → folders(id)
owner_id         VARCHAR(36) FOREIGN KEY → users(id)
version          INT DEFAULT 1
is_public        BOOLEAN DEFAULT false
created_at       TIMESTAMP
updated_at       TIMESTAMP
```

#### notifications
```sql
id               VARCHAR(36) PRIMARY KEY
user_id          VARCHAR(36) FOREIGN KEY → users(id)
type             VARCHAR(50)
title            VARCHAR(255)
message          TEXT
is_read          BOOLEAN DEFAULT false
action_url       VARCHAR(500)
created_at       TIMESTAMP
```

### 8.3 Indexes

**Performance Optimization**:
```sql
-- User lookups
CREATE INDEX idx_users_email ON users(email);
CREATE INDEX idx_users_role ON users(role);

-- Task queries
CREATE INDEX idx_tasks_project_id ON tasks(project_id);
CREATE INDEX idx_tasks_assignee_id ON tasks(assignee_id);
CREATE INDEX idx_tasks_status ON tasks(status);
CREATE INDEX idx_tasks_task_key ON tasks(task_key);
CREATE INDEX idx_tasks_due_date ON tasks(due_date);

-- Time tracking
CREATE INDEX idx_time_logs_user_id ON time_logs(user_id);
CREATE INDEX idx_time_logs_task_id ON time_logs(task_id);
CREATE INDEX idx_time_logs_start_time ON time_logs(start_time);

-- Notifications
CREATE INDEX idx_notifications_user_id ON notifications(user_id);
CREATE INDEX idx_notifications_is_read ON notifications(is_read);

-- Documents
CREATE INDEX idx_documents_owner_id ON documents(owner_id);
CREATE INDEX idx_documents_folder_id ON documents(folder_id);
```

---

## 9. API Documentation

### 9.1 Authentication

All API requests (except login/register) require JWT authentication.

**Headers**:
```
Authorization: Bearer <jwt_token>
```

**Authentication Flow**:
```
POST /api/auth/login
Body: { "email": "user@example.com", "password": "password123" }
Response: { "token": "eyJhbGc...", "user": {...} }

// Use token in subsequent requests
GET /api/tasks
Headers: { "Authorization": "Bearer eyJhbGc..." }
```

### 9.2 API Response Format

**Success Response**:
```json
{
  "success": true,
  "data": { ... },
  "pagination": {
    "page": 1,
    "limit": 50,
    "total": 150,
    "totalPages": 3
  }
}
```

**Error Response**:
```json
{
  "success": false,
  "error": "Error message",
  "code": "ERROR_CODE",
  "details": { ... }
}
```

### 9.3 Complete API Endpoints

#### Authentication
```
POST   /api/auth/register          - Register new user
POST   /api/auth/login             - Login
POST   /api/auth/google            - Google OAuth
POST   /api/auth/change-password   - Change password
GET    /api/auth/users             - List users (admin)
```

#### Projects
```
GET    /api/projects               - List projects
POST   /api/projects               - Create project
GET    /api/projects/:id           - Get project
PATCH  /api/projects/:id           - Update project
DELETE /api/projects/:id           - Delete project
GET    /api/projects/:id/members   - Get members
POST   /api/projects/:id/members   - Add member
DELETE /api/projects/:id/members/:userId - Remove member
GET    /api/projects/:id/settings  - Get settings
PATCH  /api/projects/:id/settings  - Update settings
```

#### Tasks
```
GET    /api/tasks                  - List tasks
POST   /api/tasks                  - Create task
GET    /api/tasks/:id              - Get task
PATCH  /api/tasks/:id              - Update task
DELETE /api/tasks/:id              - Delete task
POST   /api/tasks/:id/comments     - Add comment
GET    /api/tasks/:id/comments     - List comments
POST   /api/tasks/:id/time-logs    - Log time
GET    /api/tasks/:id/time-logs    - Get time logs
POST   /api/tasks/:id/attachments  - Upload file
POST   /api/tasks/:id/summarize    - AI summary
POST   /api/tasks/:id/qa           - Ask question
GET    /api/tasks/by-key/:key      - Get by key (PROJ-123)
```

#### Requirements
```
GET    /api/projects/:projectId/requirements     - List
POST   /api/projects/:projectId/requirements     - Create
GET    /api/projects/:projectId/requirements/:id - Get
PATCH  /api/projects/:projectId/requirements/:id - Update
DELETE /api/projects/:projectId/requirements/:id - Delete
POST   /api/projects/:projectId/requirements/:id/estimate-loe - AI estimate
POST   /api/projects/:projectId/requirements/:id/approve-loe  - Approve
POST   /api/projects/:projectId/requirements/:id/reject-loe   - Reject
```

#### Change Requests
```
GET    /api/change-requests        - List
POST   /api/change-requests        - Create
GET    /api/change-requests/:id    - Get
PATCH  /api/change-requests/:id    - Update
DELETE /api/change-requests/:id    - Delete
POST   /api/change-requests/:id/approve - Approve
POST   /api/change-requests/:id/reject  - Reject
```

#### Documentation
```
GET    /api/documentation          - List documents
POST   /api/documentation          - Create document
GET    /api/documentation/:id      - Get document
PATCH  /api/documentation/:id      - Update document
DELETE /api/documentation/:id      - Delete document
GET    /api/documentation/:id/versions - Get versions
POST   /api/documentation/:id/share    - Create share link
GET    /api/documentation/shared/:token - Access shared
```

#### Analytics
```
GET /api/analytics/tasks-by-status      - Task distribution
GET /api/analytics/completion-over-time - Trends
GET /api/analytics/time-by-project      - Time stats
GET /api/analytics/billing-analysis     - Billing
GET /api/analytics/user-productivity    - User metrics
GET /api/analytics/productivity/:userId - User AI insights
```

#### Notifications
```
GET    /api/notifications              - List
GET    /api/notifications/unread-count - Count
PATCH  /api/notifications/:id/read     - Mark read
PATCH  /api/notifications/read-all     - Mark all read
DELETE /api/notifications/:id          - Delete
```

#### Dashboard
```
GET /api/dashboard/intelligent-data - AI-powered dashboard data
```

#### Groups
```
GET    /api/groups                 - List groups
POST   /api/groups                 - Create group
GET    /api/groups/:id             - Get group
PATCH  /api/groups/:id             - Update group
DELETE /api/groups/:id             - Delete group
POST   /api/groups/:id/members     - Add member
DELETE /api/groups/:id/members/:userId - Remove member
POST   /api/groups/:id/permissions - Add permission
DELETE /api/groups/:id/permissions/:permissionId - Remove permission
```

---

## 10. Security & Access Control

### 10.1 Authentication

**JWT Token Structure**:
```json
{
  "header": {
    "alg": "HS256",
    "typ": "JWT"
  },
  "payload": {
    "id": "user_id",
    "email": "user@example.com",
    "role": "developer",
    "iat": 1704720000,
    "exp": 1704806400
  }
}
```

**Token Expiration**: 24 hours

**Password Requirements**:
- Minimum 8 characters
- At least one uppercase letter
- At least one number
- Hashed using bcrypt (cost factor: 10)

### 10.2 Permission System

#### RBAC (Role-Based Access Control)

**Implementation**: `backend/src/config/permissions.ts`

**Permission Enum**:
```typescript
enum Permission {
  USER_VIEW, USER_CREATE, USER_EDIT, USER_DELETE,
  PROJECT_VIEW, PROJECT_CREATE, PROJECT_EDIT, PROJECT_DELETE,
  TASK_VIEW, TASK_CREATE, TASK_EDIT, TASK_DELETE,
  DOCUMENT_VIEW, DOCUMENT_CREATE, DOCUMENT_EDIT, DOCUMENT_DELETE,
  // ... etc
}
```

**Role Permissions Matrix**:
```typescript
const RolePermissions = {
  admin: [ALL_PERMISSIONS],
  manager: [USER_VIEW, USER_EDIT, PROJECT_*, TASK_*, ...],
  project_lead: [PROJECT_VIEW, PROJECT_EDIT, TASK_*, ...],
  developer: [PROJECT_VIEW, TASK_VIEW, TASK_EDIT, ...],
  requestor: [PROJECT_VIEW, TASK_VIEW, REQUIREMENT_*, ...]
};
```

#### ABAC (Attribute-Based Access Control)

**Implementation**: `backend/src/services/abac.service.ts`

**Rules**:
1. **Task Editing**:
   - Developers can edit only assigned tasks
   - Project leads can edit any task in their projects
   - Managers/admins can edit any task

2. **Document Access**:
   - Owners have full access
   - Explicit permissions (Owner/Editor/Viewer)
   - Folder permissions inherited

3. **Requestor Rules**:
   - Can reopen tasks if:
     - They are project members, OR
     - Task is linked to their requirement, OR
     - Task is linked to their change request

**Evaluation Flow**:
```typescript
async evaluateAccess(context: AccessContext) {
  // 1. Check ownership
  if (resource.created_by === user.id) return allow;

  // 2. Check resource state
  if (resource.status === 'Cancelled') return deny;

  // 3. Check role-specific rules
  if (userRole === 'developer' && resource.assignee_id === user.id) return allow;

  // 4. Check project membership
  if (isProjectMember(user.id, resource.project_id)) return allow;

  return deny;
}
```

#### GBAC (Group-Based Access Control)

**Implementation**: `backend/src/services/gbac.service.ts`

**Group Structure**:
```typescript
Group {
  id, name, description,
  members: User[],
  permissions: GroupPermission[]
}

GroupPermission {
  permission: Permission,
  resource_type: 'project' | 'document' | 'task',
  resource_id?: string
}
```

**Permission Inheritance**:
- User inherits all permissions from groups they belong to
- Group permissions override base role permissions
- Most permissive wins (if any group allows, user is allowed)

### 10.3 Security Best Practices

**Implemented Measures**:

1. **Input Validation**
   - express-validator for all inputs
   - SQL injection prevention (Prisma ORM)
   - XSS protection (sanitized HTML)

2. **Rate Limiting**
   - API rate limits: 100 requests/15 minutes
   - Login attempts: 5 failures → 15 min lockout

3. **Security Headers** (Helmet.js)
   - Content-Security-Policy
   - X-Frame-Options: DENY
   - X-Content-Type-Options: nosniff
   - Strict-Transport-Security

4. **CORS Configuration**
   - Whitelist allowed origins
   - Credentials support
   - Preflight caching

5. **File Upload Security**
   - Size limits: 10MB per file
   - Type validation (whitelist)
   - Virus scanning (optional)
   - S3 bucket policies

6. **Audit Logging**
   - Permission changes logged
   - User actions logged
   - Failed login attempts tracked
   - Sensitive operations audited

---

## 11. Deployment Guide

### 11.1 Prerequisites

**System Requirements**:
- Node.js 20+ (LTS)
- MySQL 8.0+
- Redis (optional, for caching)
- 2GB RAM minimum
- 10GB disk space

**Environment Variables**:
```env
# Database
DATABASE_URL="mysql://user:password@localhost:3306/altius_tracker"

# JWT
JWT_SECRET="your-secret-key-here"
JWT_EXPIRES_IN="24h"

# OpenAI
OPENAI_API_KEY="sk-..."
OPENAI_MODEL="gpt-4"

# AWS S3
AWS_REGION="us-east-1"
AWS_ACCESS_KEY_ID="..."
AWS_SECRET_ACCESS_KEY="..."
AWS_S3_BUCKET="altius-files"

# Email
SMTP_HOST="smtp.gmail.com"
SMTP_PORT=587
SMTP_USER="your-email@gmail.com"
SMTP_PASS="app-password"
SMTP_FROM="Altius Tracker <noreply@tracker.com>"

# Frontend URL
CLIENT_URL="http://localhost:5173"

# Server
PORT=3000
NODE_ENV="production"
```

### 11.2 Docker Deployment

**docker-compose.yml**:
```yaml
version: '3.8'

services:
  mysql:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: altius_tracker
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql

  backend:
    build: ./backend
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: mysql://root:root@mysql:3306/altius_tracker
      JWT_SECRET: ${JWT_SECRET}
      OPENAI_API_KEY: ${OPENAI_API_KEY}
    depends_on:
      - mysql
    volumes:
      - ./backend:/app
      - /app/node_modules

  frontend:
    build: ./frontend
    ports:
      - "80:80"
    depends_on:
      - backend

volumes:
  mysql_data:
```

**Deployment Steps**:
```bash
# 1. Clone repository
git clone https://github.com/your-org/altius-tracker.git
cd altius-tracker

# 2. Configure environment
cp .env.example .env
# Edit .env with your values

# 3. Start services
docker-compose up -d

# 4. Run migrations
docker-compose exec backend npx prisma migrate deploy

# 5. Seed database (optional)
docker-compose exec backend npm run seed

# 6. Access application
# Frontend: http://localhost:80
# Backend: http://localhost:3000
```

### 11.3 Manual Deployment

**Backend Setup**:
```bash
cd backend

# Install dependencies
npm install

# Generate Prisma client
npx prisma generate

# Run migrations
npx prisma migrate deploy

# Build TypeScript
npm run build

# Start production server
npm start
# OR use PM2
pm2 start dist/index.js --name altius-backend
```

**Frontend Setup**:
```bash
cd frontend

# Install dependencies
npm install

# Build for production
npm run build

# Serve with nginx
# Copy dist/ to /var/www/altius-tracker
```

**Nginx Configuration**:
```nginx
server {
    listen 80;
    server_name tracker.example.com;

    root /var/www/altius-tracker;
    index index.html;

    # Frontend
    location / {
        try_files $uri $uri/ /index.html;
    }

    # API Proxy
    location /api {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }

    # WebSocket (Socket.IO)
    location /socket.io {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

### 11.4 Database Migrations

**Create Migration**:
```bash
npx prisma migrate dev --name add_tags_feature
```

**Apply Migration (Production)**:
```bash
npx prisma migrate deploy
```

**Rollback** (Manual):
```bash
# Prisma doesn't support automatic rollback
# You must create a new migration that reverses changes
npx prisma migrate dev --name revert_tags_feature
```

### 11.5 Backup & Recovery

**Database Backup**:
```bash
# Backup
mysqldump -u root -p altius_tracker > backup_$(date +%Y%m%d).sql

# Restore
mysql -u root -p altius_tracker < backup_20240108.sql
```

**File Storage Backup**:
```bash
# Sync S3 bucket
aws s3 sync s3://altius-files ./backups/files/

# Restore
aws s3 sync ./backups/files/ s3://altius-files
```

### 11.6 Monitoring

**Recommended Tools**:
- **PM2**: Process management and monitoring
- **Prometheus + Grafana**: Metrics and dashboards
- **Sentry**: Error tracking
- **Datadog**: APM and logging
- **UptimeRobot**: Uptime monitoring

**Health Check Endpoint**:
```
GET /api/health
Response: { "status": "ok", "uptime": 12345, "database": "connected" }
```

---

## 12. User Guide

### 12.1 Getting Started

#### Creating Your First Project

1. **Login** to Altius Tracker
2. **Navigate** to Projects page
3. **Click** "+ New Project" button
4. **Fill in** project details:
   - Project Name (e.g., "Customer Portal")
   - Project Code (e.g., "CP" → generates CP-1, CP-2...)
   - Description
   - Project Lead
5. **Click** "Create Project"

#### Adding Team Members

1. **Open** project detail page
2. **Navigate** to "Members" tab
3. **Click** "+ Add Member"
4. **Select** user from dropdown
5. **Choose** role (Developer, Project Lead)
6. **Click** "Add"

### 12.2 Task Management

#### Creating a Task

1. **Navigate** to Tasks page
2. **Click** "+ New Task"
3. **Fill in** details:
   - Title
   - Description (rich text)
   - Type (Story, Bug, Task)
   - Priority
   - Assignee
   - Due Date
   - Estimated Hours
4. **Click** "Create Task"

#### Kanban Board

**Features**:
- Drag tasks between columns
- Filter by project, status, priority
- Quick actions on cards
- Swimlanes (by assignee, priority)
- WIP limits per column

**Usage**:
1. **Select** project from dropdown
2. **View** tasks organized by status
3. **Drag** task cards to change status
4. **Click** card to view details
5. **Use** filters to focus on specific tasks

#### Task Comments

**Adding Comments**:
1. **Open** task detail page
2. **Scroll** to Comments section
3. **Type** your comment (supports rich text)
4. **Mention** users with @username
5. **Attach** files if needed
6. **Click** "Add Comment"

**@Mentions**:
- Type `@` to see user list
- Select user to mention
- User receives notification

### 12.3 Time Tracking

#### Starting a Timer

1. **Navigate** to task detail page
2. **Click** "Start Timer" button
3. **Timer** runs in background
4. **Work** on the task
5. **Click** "Stop Timer" when done
6. **Add** notes to time log
7. **Mark** as Billable/Non-billable

**Notes**:
- Only ONE active timer per user
- Timer survives page refresh
- Timer shows elapsed time in real-time

#### Manual Time Entry

1. **Open** task detail page
2. **Click** "Log Time" button
3. **Enter**:
   - Start time
   - End time (or duration)
   - Notes
   - Billing status
4. **Click** "Log Time"

### 12.4 Requirements & LOE

#### Submitting a Requirement (Requestor)

1. **Navigate** to "My Requests" page
2. **Click** "+ New Requirement"
3. **Fill in**:
   - Project
   - Title
   - Description (detailed requirements)
   - Business justification
4. **Click** "Submit Requirement"

**What Happens Next**:
1. Project Manager reviews requirement
2. System generates AI LOE estimation (or manual estimation)
3. Manager approves/rejects LOE
4. If approved, development team creates task(s)
5. You can track progress in "My Requests"

#### AI LOE Estimation (Manager)

1. **Navigate** to Requirements page
2. **Find** pending requirement
3. **Click** "Estimate LOE"
4. **Choose** "AI Estimation"
5. **Review** AI-generated estimate:
   - Low/Medium/High hours
   - Confidence score
   - Assumptions
   - Risks
6. **Adjust** if needed
7. **Click** "Approve Estimation"

### 12.5 Documentation

#### Creating a Document

1. **Navigate** to Documentation page
2. **Click** "+ New Document"
3. **Enter** title
4. **Choose** folder (optional)
5. **Select** editor type:
   - Rich Text (default)
   - Whiteboard (Excalidraw)
   - Diagram (Draw.io)
6. **Create** content
7. **Auto-saves** as you type

#### Sharing a Document

1. **Open** document
2. **Click** "Share" button
3. **Choose** share method:
   - **Specific Users**: Select users and permission level
   - **Public Link**: Anyone with link can access
4. **Set** options:
   - Password protection
   - Expiration date
5. **Click** "Create Share Link"
6. **Copy** link to share

#### Document Versioning

- **Auto-versioning**: Every save creates a version
- **View History**: Click "Version History"
- **Compare Versions**: Side-by-side comparison
- **Rollback**: Restore previous version

### 12.6 Analytics & Reports

#### Viewing Analytics

1. **Navigate** to Analytics page
2. **View** default dashboard:
   - Task status distribution
   - Time logged by project
   - Productivity metrics
3. **Filter** by:
   - Date range
   - Project
   - User
   - Task type
4. **Export** to Excel if needed

#### EOD Reports

**Automatic Generation**:
- Runs daily at 21:00 IST
- Emails sent to project leads/managers
- CSV attachment included

**Manual Generation**:
1. **Navigate** to Reports page
2. **Click** "Generate EOD Report"
3. **Select** date range
4. **Choose** users (optional)
5. **Click** "Generate"
6. **Download** or email report

### 12.7 Keyboard Shortcuts

**Global Shortcuts**:
- `Cmd/Ctrl + K` - Command Palette
- `/` - Focus search
- `?` - Show shortcuts help
- `H` - Go to Dashboard
- `P` - Go to Projects
- `T` - Start/Stop Timer
- `A` - Go to Analytics

**Task Board**:
- Arrow Keys - Navigate cards
- Enter - Open selected card
- Escape - Close dialogs

### 12.8 Notifications

**Types**:
- Task assigned to you
- Mentioned in comment
- Task status changed
- LOE approved/rejected
- Change request approved
- Document shared

**Managing Notifications**:
1. **Click** bell icon in header
2. **View** unread notifications
3. **Click** notification to view
4. **Mark** as read
5. **Click** "Mark all read" to clear all

**Email Settings**:
1. **Navigate** to Profile page
2. **Click** "Notification Settings"
3. **Toggle** email notifications on/off
4. **Select** events to receive emails for
5. **Save** settings

---

## Appendix A: Troubleshooting

### Common Issues

**Issue**: "Cannot connect to database"
**Solution**:
- Check DATABASE_URL in .env
- Verify MySQL is running
- Test connection: `mysql -u user -p`

**Issue**: "JWT token expired"
**Solution**:
- Logout and login again
- Check JWT_EXPIRES_IN setting
- Clear browser localStorage

**Issue**: "File upload fails"
**Solution**:
- Check AWS S3 credentials
- Verify bucket permissions
- Check file size (max 10MB)

**Issue**: "AI features not working"
**Solution**:
- Verify OPENAI_API_KEY
- Check API quota/credits
- Review OpenAI service status

---

## Appendix B: API Rate Limits

| Endpoint Type | Limit | Window |
|--------------|-------|--------|
| Authentication | 5 requests | 15 minutes |
| General API | 100 requests | 15 minutes |
| File Upload | 10 uploads | 1 hour |
| AI Features | 20 requests | 1 hour |

---

## Appendix C: Support

**Documentation**: https://docs.altius-tracker.com
**Email Support**: support@altius-tracker.com
**GitHub Issues**: https://github.com/altius/tracker/issues
**Community Forum**: https://community.altius-tracker.com

---

## Appendix D: Glossary

- **ABAC**: Attribute-Based Access Control
- **CR**: Change Request
- **EOD**: End of Day
- **Epic**: Large feature containing multiple tasks
- **GBAC**: Group-Based Access Control
- **JWT**: JSON Web Token
- **LOE**: Level of Effort (time estimation)
- **RBAC**: Role-Based Access Control
- **Requestor**: Client or stakeholder submitting requirements
- **Sprint**: Time-boxed development period
- **WIP**: Work In Progress

---

**Document Version**: 1.0
**Last Updated**: January 2026
**Prepared by**: Altius Tracker Team

© 2026 Altius Project Tracker. All rights reserved.
