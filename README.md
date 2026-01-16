# Full-Stack Development Exercise: Personal Task Manager

## Overview
Build a full-stack Personal Task Manager application using **.NET 8** for the backend API and **Angular 17+** for the frontend. This exercise should take approximately **5-7 days** for an intermediate developer.

## Tech Stack
- **Backend**: .NET 8 Web API, Entity Framework Core, SQL Server/SQLite
- **Frontend**: Angular 17+, TypeScript, Angular Material/Bootstrap (optional)
- **Testing**: xUnit/NUnit (backend), Jasmine/Karma (frontend)
- **Version Control**: Git

## Backend Requirements (.NET 8 API)

### Task Entity
Create a `Task` entity with the following properties:
- `Id` (int, primary key)
- `Title` (string, required, max length: 100)
- `Description` (string, optional, max length: 500)
- `DueDate` (DateTime, required)
- `IsCompleted` (bool, default: false)
- `Priority` (enum: Low, Medium, High, default: Medium)
- `CreatedDate` (DateTime, auto-generated)
- `IsDeleted` (bool, optional for soft delete)

### API Endpoints
Implement these RESTful endpoints:

#### Task Management
- `GET /api/tasks` - Get all tasks (with optional filtering)
- `GET /api/tasks/{id}` - Get task by ID
- `POST /api/tasks` - Create new task
- `PUT /api/tasks/{id}` - Update existing task
- `DELETE /api/tasks/{id}` - Delete task (hard or soft delete)

#### Filtering
- `GET /api/tasks/filter` - Filter tasks by:
  - `status` (completed/incomplete/all)
  - `priority` (low/medium/high)
  - Example: `/api/tasks/filter?status=incomplete&priority=high`

### Validation Rules
- Title: Required, 3-100 characters
- Description: Optional, max 500 characters
- DueDate: Required, must be in the future or today
- Priority: Must be valid enum value

### Database
- Use Entity Framework Core Code-First approach
- Configure SQL Server (or SQLite for simplicity)
- Create and apply migrations
- Seed initial data (optional)

## Frontend Requirements (Angular 17+)

### Project Structure
```
src/app/
├── components/
│   ├── task-list/
│   │   ├── task-list.component.ts
│   │   ├── task-list.component.html
│   │   └── task-list.component.css
│   ├── task-form/
│   │   ├── task-form.component.ts
│   │   ├── task-form.component.html
│   │   └── task-form.component.css
│   └── task-filter/
│       ├── task-filter.component.ts
│       ├── task-filter.component.html
│       └── task-filter.component.css
├── services/
│   └── task.service.ts
├── models/
│   └── task.model.ts
├── app.component.ts
├── app.module.ts
└── app-routing.module.ts
```

### Components to Implement

#### 1. TaskListComponent
- Display tasks in a table or card layout
- Show columns: Title, Description, Due Date, Priority, Status
- Include checkboxes to mark tasks as complete/incomplete
- Add "Edit" and "Delete" buttons for each task
- Show loading state while fetching data
- Handle empty state (no tasks)

#### 2. TaskFormComponent
- Create a reactive form for adding/editing tasks
- Form fields:
  - Title (text input, required)
  - Description (textarea, optional)
  - Due Date (date picker, required)
  - Priority (dropdown: Low/Medium/High)
- Form validation matching backend rules
- Submit button (disabled when form invalid)
- Cancel button to return to task list

#### 3. TaskFilterComponent
- Dropdown to filter by status (All/Completed/Incomplete)
- Dropdown to filter by priority (All/Low/Medium/High)
- Apply filters button (or auto-apply on change)
- Clear filters button

#### 4. TaskService
- Create service with methods:
  - `getAllTasks()`: Fetch all tasks
  - `getTaskById(id)`: Fetch single task
  - `createTask(task)`: Create new task
  - `updateTask(id, task)`: Update existing task
  - `deleteTask(id)`: Delete task
  - `filterTasks(status, priority)`: Filter tasks
- Handle HTTP errors properly
- Use environment variables for API base URL

### Models
Create TypeScript interfaces:
```typescript
export enum Priority {
  Low = 'Low',
  Medium = 'Medium',
  High = 'High'
}

export interface Task {
  id: number;
  title: string;
  description?: string;
  dueDate: Date;
  isCompleted: boolean;
  priority: Priority;
  createdDate: Date;
  isDeleted?: boolean;
}
```

## Testing Requirements

### Backend Tests (xUnit/NUnit)
- Write at least 2-3 unit tests for:
  - Task controller methods
  - Validation logic
  - Repository/data access layer (if using)

### Frontend Tests (Jasmine/Karma)
- Write at least 2-3 component tests for:
  - TaskFormComponent form validation
  - TaskListComponent data display
  - TaskService HTTP calls (using HttpClientTestingModule)

## Git Workflow
1. Initialize Git repository
2. Create meaningful commit messages
3. Use feature branches (optional but recommended)
4. Include a `.gitignore` file for both .NET and Angular

## Success Criteria
- [ ] Backend API is functional and returns proper HTTP status codes
- [ ] All CRUD operations work correctly
- [ ] Frontend components render and function properly
- [ ] Form validation works on both frontend and backend
- [ ] Basic error handling is implemented
- [ ] Tests pass
- [ ] Code is clean and well-organized
- [ ] README includes setup instructions

## Stretch Goals (Optional)
If you complete the core requirements early, try implementing:

### 1. Authentication & Authorization
- Add User entity with email/password
- Implement JWT-based authentication
- Secure endpoints with `[Authorize]` attribute
- Add login/register pages in Angular

### 2. Advanced Features
- Server-side pagination (`GET /api/tasks?page=1&pageSize=10`)
- Task categories/tags
- Due date reminders
- Export tasks to CSV/PDF

### 3. UI/UX Improvements
- Drag-and-drop to reorder tasks
- Dark/light theme toggle
- Responsive design for mobile
- Toast notifications for actions

### 4. DevOps
- Dockerize the application
- Create Docker Compose file
- Add GitHub Actions CI/CD pipeline

## Setup Instructions
Add your setup instructions here, including:
- Prerequisites (.NET SDK 8+, Node.js, Angular CLI)
- Database setup
- How to run the application
- How to run tests

## Time Allocation Guide
- **Day 1-2**: Backend setup, entity, database, basic endpoints
- **Day 3-4**: Frontend setup, components, service integration
- **Day 5**: Testing, validation, error handling
- **Day 6**: Polish, documentation, final checks
- **Day 7**: Buffer for issues or stretch goals

## Submission
1. Push your code to a GitHub repository
2. Include this README with your setup instructions
3. Ensure the application runs without errors
4. Be prepared to walk through your code and decisions
