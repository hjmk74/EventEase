<div align="center">

# ✳ EventEase

### Discover events. Save your spot. Keep every guest in the loop.

A Blazor event management application built with **C# and .NET 8**. EventEase brings event discovery, attendee registration and attendance tracking together in one clean, responsive experience.

[Features](#-features) · [Tech Stack](#-tech-stack) · [Getting Started](#-getting-started) · [Project Structure](#-project-structure) · [Notes](#-project-notes)

</div>

---

##  Overview

EventEase is a course project focused on building an interactive event management experience. Visitors can explore upcoming events, register with their contact details, and review attendee check-ins through an attendance dashboard.

The interface uses a refreshed visual identity with responsive layouts, event category cards, clear registration states and an easy-to-scan attendance table.

##  Screenshots

Explore the main EventEase experience:

<table>
  <tr>
    <td width="50%" align="center">
      <strong>Home</strong><br />
      <img src="docs/images/eventease-home-showcase.png" alt="EventEase home page" width="100%" />
    </td>
    <td width="50%" align="center">
      <strong>Event Registration</strong><br />
      <img src="docs/images/eventease-register-showcase.png" alt="EventEase event registration page" width="100%" />
    </td>
  </tr>
  <tr>
    <td colspan="2" align="center">
      <strong>Attendance Dashboard</strong><br />
      <img src="docs/images/eventease-attendance-showcase.png" alt="EventEase attendance dashboard" width="100%" />
    </td>
  </tr>
</table>

##  Features

- **Event discovery** — Browse upcoming events with category, date, location and capacity information.
- **Event registration** — Register for an event using a validated form.
- **Registration checks** — Prevent duplicate email registrations for the same event and reject registrations when an event is full.
- **Session state** — Keep a simple in-app record of the registered attendee.
- **Attendance dashboard** — Review guest lists, search by attendee name or email, and mark guests as present.
- **Attendance summary** — View registered, present, not-arrived and attendance-rate figures.
- **Responsive interface** — Layouts designed for desktop, tablet and mobile screens.

##  Tech Stack

| Area | Technology |
| --- | --- |
| Framework | Blazor |
| Runtime | .NET 8 / ASP.NET Core |
| Language | C# |
| UI | Razor Components, HTML, CSS |
| Rendering | Interactive Server |
| Validation | Data Annotations and Blazor EditForm |
| State and services | Dependency Injection, scoped services |

##  Getting Started

### Prerequisites

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Git

### Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/hjmk74/EventEase.git
   ```

2. Open the project folder:

   ```bash
   cd EventEase
   ```

3. Restore dependencies:

   ```bash
   dotnet restore
   ```

4. Run the application:

   ```bash
   dotnet run
   ```

5. Open the local URL shown in the terminal.

##  Project Structure

```text
EventEase/
├── Components/
│   ├── Layout/
│   │   └── MainLayout.razor
│   ├── Pages/
│   │   ├── Home.razor
│   │   ├── Register.razor
│   │   └── Attendance.razor
│   └── Shared/
│       └── EventCard.razor
├── Models/
│   ├── Event.cs
│   ├── Registration.cs
│   └── AttendanceRecord.cs
├── Services/
│   ├── EventService.cs
│   ├── AttendanceService.cs
│   └── SessionService.cs
├── wwwroot/
│   └── css/
│       └── app.css
├── Program.cs
└── EventEase.csproj
```

##  Application Pages

| Page | Route | Purpose |
| --- | --- | --- |
| Events | `/` | Explore the available events |
| Registration | `/register` | Register for an event |
| Event registration | `/register/{EventId}` | Open registration with an event preselected |
| Attendance | `/attendance` | Search guests and manage check-ins |

##  Project Notes

- This is a learning/demo project. Events, registrations and attendance are held in in-memory services; there is no database or persistent storage.
- Data is not intended to survive an application restart. The app is not configured as a production event-booking service.
- The application uses Blazor Interactive Server, so it requires an ASP.NET Core server to run. It cannot be hosted as a static site on GitHub Pages without changing the application architecture.

##  Development

GitHub Copilot was used as a development aid for selected tasks, including component work, routing, validation and debugging. The code was reviewed and adapted during implementation.

---

<div align="center">

**EventEase** · A .NET 8 Blazor learning project

Built with curiosity and a focus on clean user experience.

</div>
