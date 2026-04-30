# Component Architecture Refactor

## Components Created

### `DashboardHeader`
- **Responsibility:** Renders the page-specific header including the app logo, greeting, and user avatar.
- **Location:** `dashboard/`
- **Reason:** Contains layout and styling specific to the dashboard page. It is not designed to be generic.
- **Props:** None currently. It is hardcoded for the dashboard. If needed, it could accept a `userName` prop in the future.

### `StatCard`
- **Responsibility:** Renders a generic statistical card with a title, value, optional subtitle, and customizable value color. Also supports children for custom content like a progress bar.
- **Location:** `shared/`
- **Reason:** The layout of a stat card (title above a big number) is a very common UI pattern and could be used anywhere in the application.
- **Props:** 
  - `title` (string): The label for the statistic.
  - `value` (string | number): The main numeric value to display.
  - `valueColor` (string, optional): Allows customizing the main value color.
  - `subtitle` (string, optional): A small text under the value.
  - `children` (ReactNode, optional): To support custom UI (like the progress bar).

### `StatsRow`
- **Responsibility:** Composes multiple `StatCard` components to display the summary statistics for the dashboard.
- **Location:** `dashboard/`
- **Reason:** It specifically knows about the "Total Tasks", "Completed", "Remaining", and "Progress" stats, which is dashboard-specific logic.
- **Props:** 
  - `totalCount` (number): Used for Total and Remaining cards.
  - `completedCount` (number): Used for Completed and Remaining cards.
  - `progressPercent` (number): Used for the Progress card.

### `AddTaskInput`
- **Responsibility:** Provides the UI for creating a new task, including the input field and submit button.
- **Location:** `dashboard/`
- **Reason:** It specifically interacts with the task-creation logic of the dashboard.
- **Props:** 
  - `newTask` (string): The current value of the input.
  - `setNewTask` (function): Updates the input value state.
  - `addTask` (function): The handler called when submitting the new task.

### `TaskFilterBar`
- **Responsibility:** Renders the controls for filtering (All/Active/Completed) and searching tasks.
- **Location:** `dashboard/`
- **Reason:** The layout and the specific filters ("active", "completed") are tied to the dashboard's needs.
- **Props:** 
  - `filter` (string): Current active filter.
  - `setFilter` (function): Updates the active filter.
  - `searchQuery` (string): Current search input value.
  - `setSearchQuery` (function): Updates the search input state.

### `TaskItem`
- **Responsibility:** Renders a single task row with toggle and delete buttons.
- **Location:** `shared/`
- **Reason:** A task item might be needed in other contexts, such as a "Upcoming Tasks" widget on a home page, or a mobile-specific view. It only needs task data and callbacks.
- **Props:** 
  - `task` (object): The task data to render.
  - `toggleTask` (function): Called to toggle completion status.
  - `deleteTask` (function): Called to delete the task.

### `TaskList`
- **Responsibility:** Renders a list of `TaskItem` components or a "No tasks found" empty state if the list is empty.
- **Location:** `dashboard/`
- **Reason:** It composes `TaskItem` components specifically for the dashboard layout and provides the specific empty state design.
- **Props:** 
  - `tasks` (array): The filtered list of tasks to render.
  - `toggleTask` (function): Passed down to `TaskItem`.
  - `deleteTask` (function): Passed down to `TaskItem`.

## What I would do differently if the app were 10× larger
If the application were significantly larger, managing all state in `DashboardPage.jsx` and passing it down via props (prop drilling) would become cumbersome. 

1. **State Management:** I would introduce a state management solution (like React Context, Redux, or Zustand) to manage the global tasks state. This would allow nested components to access and mutate tasks directly without passing callbacks down through multiple layers.
2. **Local State:** For components like `AddTaskInput` and `TaskFilterBar`, I would keep their state strictly local if possible. `AddTaskInput` could manage its own `newTask` state and only call an `onAdd(text)` prop.
3. **Component Splitting:** I would extract the progress bar logic from `StatsRow` into its own `ProgressBar` shared component to make it more reusable.
4. **CSS Modules / Styled Components:** I would move away from inline styles and use CSS Modules, Styled Components, or Tailwind CSS for more maintainable and scalable styling.
