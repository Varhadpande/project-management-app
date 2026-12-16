# TaskKey: Project Management Canvas App (Power Apps)

A responsive **Power Apps Canvas App** for managing projects and their tasks. It uses **SharePoint Online** lists as the data store and the **Office 365 Users** connector for the signed-in user's profile. Users can create, view, edit and delete projects and tasks, see tasks on a status board, and track completion progress for each project, all without editing SharePoint lists directly.

---

## Table of Contents
1. [Features](#features)
2. [Architecture](#architecture)
3. [Tech Stack](#tech-stack)
4. [Data Model](#data-model)
5. [Reusable Components](#reusable-components)
6. [Screens](#screens)
7. [Key Power Fx Snippets](#key-power-fx-snippets)
8. [Responsive Design](#responsive-design)
9. [Security and Governance](#security-and-governance)
10. [Setup and Deployment](#setup-and-deployment)
11. [Testing](#testing)
12. [Known Gaps and Roadmap](#known-gaps-and-roadmap)

---

## Features

| Area | Capability |
|---|---|
| Navigation | Collapsible left menu for Home, Tasks and Projects |
| Tasks | Status board (To-Do, In Progress, Ready for QA, Completed), plus create, edit and delete |
| Projects | Browse by status, create, edit and delete |
| Relationships | Tasks store the parent project's SharePoint ID |
| Progress | Completed vs total tasks shown on each project card |
| Responsive UI | Containers, form breakpoints and flexible galleries |
| UX | Current user name and photo, modal popups, delete confirmation, success notifications |

## Architecture
Power Apps Canvas App (TaskKey)
│
├── SharePoint Online
│ ├── Projects list
│ └── Tasks list
│
├── Office 365 Users connector (signed-in user profile and photo)
│
└── Reusable components
├── Left Navigation
├── Top Header
├── Add Popup
└── Delete Confirmation Popup

Global variables hold user context, selected records and popup state.

## Tech Stack

| Layer | Technology |
|---|---|
| UI | Power Apps Canvas App (Tablet layout) |
| Data | SharePoint Online lists |
| Identity | Office 365 Users connector |
| Logic | Power Fx |
| Assets | SVG icons |

## Data Model

### Projects (parent)
| Column | Type | Required |
|---|---|---|
| ID | System number | System |
| Title | Single line of text | Yes |
| Description | Multiple lines of text | No |
| Start Date, Due Date | Date and time | No |
| Status | Choice: In Progress, Completed | Yes |
| Assigned To | Person or Group (multi-select) | No |
| Attachments | SharePoint attachments | No |

### Tasks (child)
| Column | Type | Required |
|---|---|---|
| ID | System number | System |
| Title | Single line of text | Yes |
| Project ID | Number | Recommended |
| Description | Multiple lines of text | No |
| Start Date, Due Date | Date and time | No |
| Status | Choice: To-Do, In Progress, Ready for QA, Completed | Yes |
| Priority | Choice: Low, Medium, High | Yes |
| Assigned To | Person or Group (multi-select) | No |
| Attachments | SharePoint attachments | No |

### Relationship
Projects.ID (1) ────────< Tasks.Project ID (many)

The link is a numeric `Project ID` column, not a native SharePoint Lookup column. In the task form, a combo box shows project titles and writes the selected project's ID.

## Reusable Components

| Component | Purpose |
|---|---|
| **Left Navigation** | Collapsible sidebar (200 px open, 70 px closed). It is built from a `MenuItems` table, and the active screen gets a filled icon and primary color |
| **Top Header** | Create button and current user name and photo |
| **Add Popup** | Choose New Task or New Project |
| **Delete Confirmation** | Confirms before removing a task or project |

## Screens

| Screen | Purpose |
|---|---|
| **Home** | Landing shell with navigation and header. A KPI dashboard is planned |
| **My Tasks** | Board with one column per status, plus task cards showing priority, title, description and dates |
| **My Projects** | Projects grouped by status, with completed vs total task progress |
| **Task Form** | Create or edit a task (`frmTask`), with a project combo box |
| **Project Form** | Create or edit a project (`frmProject`), with a related-tasks gallery and an Add Task action |

## Key Power Fx Snippets

**Global state (App > Formulas)**
```powerfx
CurrentUser = Office365Users.UserProfileV2(User().Email);
VarMenuOpen = true;
VarPopupAdd = false;
VarPopupDelete = false;
VarTask = Blank();
VarProject = Blank();
```

**Tasks by status (nested galleries)**
```powerfx
// Outer gallery
Choices(Tasks.Status)
// Inner gallery
Filter(Tasks, Status.Value = ThisItem.Value)
```

**Project progress**
```powerfx
CountIf(Tasks, 'Project ID' = ThisItem.ID && Status.Value = "Completed")   // completed
CountIf(Tasks, 'Project ID' = ThisItem.ID)                                  // total
```

**Project combo box (writes the numeric ID)**
```powerfx
Items: ShowColumns(Projects, "ID", "Title")
Update (data card): cmbProject.Selected.ID
```

**Related tasks on the project form**
```powerfx
SortByColumns(
  Filter(Tasks, 'Project ID' = VarProject.ID && !IsBlank('Project ID')),
  "DueDate", SortOrder.Descending
)
```

**Save and notify**
```powerfx
SubmitForm(frmTask)
OnSuccess: Set(VarTask, Blank()); Back(); Notify("Task saved", NotificationType.Success)
```

## Responsive Design
- Create a **Tablet** app and turn **Scale to fit** off.
- Use horizontal and vertical containers, with `Parent.Width` and `Parent.Height` for sizing.
- Cap form width: `Min(800, Parent.Width)`.
- Stack paired fields on narrow screens: `If(Parent.Width / 2 < 400, Parent.Width, Parent.Width / 2)`.
- Switch the related-task gallery between 1 and 2 columns: `If(App.Width < 900, 1, 2)`.
- Accessibility: use at least 12 pt input text, keep text labels beside color cues, and add accessible labels to icon-only buttons.

## Security and Governance
- The app respects each user's SharePoint permissions. Give users Contribute/Edit only on the two lists, and give auditors Read-only.
- Use separate dev, test and production environments, and package the app in a Power Platform Solution.
- Use environment variables for the SharePoint site URL, and follow naming conventions.
- Review retention, sensitivity labels and attachment policies for sensitive content.

## Setup and Deployment
1. Create the **Projects** and **Tasks** lists with the columns and choice values above.
2. Set SharePoint permissions for each user group.
3. Create the Canvas App (Tablet) with responsive settings.
4. Add the SharePoint and Office 365 Users connections.
5. Define app formulas, the theme record (`MyTheme`), the icon record and the `MenuItems` table.
6. Build the four components.
7. Build the five screens: Home, My Tasks, My Projects, Task Form and Project Form.
8. Run functional, responsive, security and user acceptance tests.
9. Publish and share with the right security groups.

## Testing
- **Functional:** navigation, status columns, create/edit/delete, project selection, progress counts and the add-related-task flow.
- **Responsive:** wide desktop, tablet landscape and portrait, mobile portrait and landscape.
- **Security:** read-only users cannot change data, and users without list access see a controlled error.

## Known Gaps and Roadmap

**Fix before production**
- Deleting a project does not handle its related tasks. Block the delete, reassign the tasks or cascade the delete.
- Add validation for date ranges (due date not before start date) and a required Project ID.
- Add `OnFailure` notifications and error logging.
- Use an explicit delete-type variable in the delete popup, so the task/project check isn't based on state alone.
- Check delegation warnings and index `Project ID`, `Status` and `Due Date` in SharePoint.

**Product ideas**
- Home dashboard with overdue tasks, upcoming due dates, workload and completion KPIs.
- Search, filter and sort.
- Role-aware actions, such as only project owners deleting projects.
- Power Automate reminders and Teams notifications.
- Comments, subtasks, dependencies and audit history.
- Power BI reporting.

**Scale-up**
- Move to Dataverse for stronger relationships, role-based security and auditing.
- Add approval workflows for task completion or stage gates.

## Screenshots
Add images of the Home, My Tasks, My Projects and form screens here.
