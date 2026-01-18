# TaskBox - Flutter Task Manager App

A beautiful, cross-platform mobile task management app built with Flutter, featuring a muted green aesthetic and Material Design principles.

## Features

✅ **View Active Tasks** - See all your pending tasks on the Home screen with task count  
✅ **Add New Tasks** - Create tasks with title, description, due date, and priority  
✅ **Task Details** - View complete task information  
✅ **Mark Complete** - Mark tasks as completed to move them out of active list  
✅ **View Completed Tasks** - Switch to Completed tab to see finished tasks  
✅ **Form Validation** - Proper input validation with helpful error messages  
✅ **Responsive Design** - Works seamlessly across different screen sizes

## Screenshots

The app matches the high-fidelity prototype with:
- Muted green background
- Clean task cards with rounded corners
- Color-coded priority badges (High: Pink, Medium: Yellow, Low: Green)
- Floating Action Button for quick task creation
- Bottom navigation for Active/Completed task views

## Tech Stack

- **Flutter** (Latest Stable)
- **Material Design 3**
- **Provider** for state management
- **UUID** for unique task IDs
- **Intl** for date formatting

## Project Structure

```
taskbox/
├── lib/
│   ├── main.dart                    # App entry point with Provider setup
│   ├── models/
│   │   ├── task.dart                # Task data model
│   │   └── priority.dart            # Priority enum
│   ├── providers/
│   │   └── task_provider.dart       # State management with ChangeNotifier
│   ├── screens/
│   │   ├── home_screen.dart         # Main screen with active tasks
│   │   ├── add_task_screen.dart     # Form for creating new tasks
│   │   ├── task_details_screen.dart # Detailed task view
│   │   └── completed_screen.dart    # Completed tasks list
│   ├── widgets/
│   │   ├── task_card.dart           # Reusable task card widget
│   │   └── priority_chip.dart       # Priority badge widget
│   └── theme/
│       └── app_theme.dart           # Color scheme and typography
```

## How to Run

### Prerequisites
- Flutter SDK installed ([Download here](https://flutter.dev/docs/get-started/install))
- Android Studio / Xcode (for emulators)
- A connected device or emulator

### Steps

1. **Navigate to project directory:**
   ```bash
   cd taskbox
   ```

2. **Get dependencies:**
   ```bash
   flutter pub get
   ```

3. **Run on Android emulator:**
   ```bash
   flutter run
   ```

4. **Or run on specific device:**
   ```bash
   # List available devices
   flutter devices
   
   # Run on specific device
   flutter run -d <device-id>
   ```

## Usage

### Adding a Task (Major Feature 1)
1. Tap the **+** button (FAB) on the Home screen
2. Fill in the form:
   - **Title**: Required field
   - **Description**: Optional
   - **Due Date**: Tap to select from date picker (required)
   - **Priority**: Select High, Medium, or Low
3. Tap **Save** to add the task
4. You'll be returned to Home with the task visible immediately

### Completing a Task (Major Feature 2)
1. Tap on any active task card to view details
2. Review all task information
3. Tap **MARK AS COMPLETE** button
4. Task is moved from Active to Completed list
5. You'll be returned to Home automatically

### Navigation
- **Bottom Navigation Bar**: Switch between Active and Completed tasks
- **Back Button**: Return to previous screen
- **Cancel Button**: Discard changes when adding a task

## Sample Data

The app comes pre-loaded with 3 sample tasks:
1. **Complete ICT725** (High priority) - Due Dec 15, 2024
2. **Study for Database Class** (Medium priority) - Due Dec 18, 2024
3. **Team Meeting** (High priority) - Due Dec 14, 2024

## State Management

Uses **Provider** pattern with `ChangeNotifier`:
- In-memory storage with `List<Task>`
- Reactive UI updates when tasks change
- Getters for `activeTasks` and `completedTasks`

## Design Principles

- **Material Design 3**: Modern, clean UI components
- **SafeArea**: Respects device notches and system UI
- **Responsive Layout**: Flexible widgets prevent overflow on small screens
- **Consistent Spacing**: Proper padding and margins throughout
- **Reusable Widgets**: DRY principle with TaskCard and PriorityChip

## Acceptance Checklist

✅ Home shows 3 sample tasks and correct active count  
✅ FAB opens Add Task screen  
✅ Saving a new task adds it to Home immediately  
✅ Tapping a task opens Task Details  
✅ Mark Complete removes it from Active and shows it in Completed  
✅ All screens linked correctly with proper back navigation  
✅ UI matches prototype style (green background, task cards, priority chips, FAB)

## Future Enhancements (Optional)

- Local persistence with SharedPreferences or Hive
- Edit existing tasks
- Delete tasks
- Filter/sort tasks by due date or priority
- Search functionality
- Task reminders/notifications

## License

This is a student project created for educational purposes.

---

Built with ❤️ using Flutter
