# To-Do List Application

A modern, fully-functional to-do list application with local storage persistence, built with vanilla HTML, CSS, and JavaScript.

## Features

✨ **Core Features:**
- ✅ Add, complete, and delete tasks
- 💾 Local storage persistence (tasks saved automatically)
- 🎨 Modern, responsive design
- 📱 Mobile-friendly interface
- 🔍 Filter tasks (All, Active, Completed)
- 📊 Real-time statistics (Total, Completed, Pending)
- 🗑️ Clear completed or all tasks
- 🔔 User notifications for actions
- ⌨️ Keyboard support (Enter to add task)
- 🎯 Smooth animations and transitions

## How to Use

1. **Add a Task**: Type in the input field and click "Add" or press Enter
2. **Mark Complete**: Click the checkbox next to a task
3. **Delete Task**: Click the trash icon
4. **Filter Tasks**: Use the filter buttons to view All, Active, or Completed tasks
5. **Clear Tasks**: 
   - "Clear Completed" - removes all completed tasks
   - "Clear All" - removes all tasks (requires confirmation)

## Local Storage Details

The application automatically saves all tasks to your browser's local storage under the key `todos_app_data`. 

### What Gets Saved:
- Task text
- Completion status
- Creation timestamp
- Completion timestamp (if completed)
- Unique task ID

### Data Structure:
```json
{
  "id": 1234567890,
  "text": "Task description",
  "completed": false,
  "createdAt": "Jan 15, 2024, 10:30 AM",
  "completedAt": null
}
```

## Technical Stack

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with gradients, animations, and responsive design
- **Vanilla JavaScript**: ES6+ with object-oriented approach

## File Structure

```
todo-app/
├── index.html      # HTML structure
├── styles.css      # All styling and animations
├── script.js       # JavaScript logic with TodoApp class
└── README.md       # This file
```

## Browser Compatibility

- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- Internet Explorer: ⚠️ Limited (no support)

## Local Storage Limits

- Most browsers: ~5-10 MB per domain
- Current app uses minimal space (typically < 50 KB for 100 tasks)

## Future Enhancements

- 🌙 Dark mode toggle
- 📥 Import/Export tasks as JSON
- 🏷️ Add tags and categories
- 🔔 Browser notifications
- 🗓️ Due dates and reminders
- 🌐 Cloud sync across devices
- 🔐 Password protection

## Tips & Tricks

- All data persists across browser sessions
- Clearing browser cache will delete your tasks
- Use browser DevTools to inspect localStorage: `localStorage.getItem('todos_app_data')`
- Export data: `copy(JSON.stringify(JSON.parse(localStorage.getItem('todos_app_data')), null, 2))`

## License

Free to use and modify for personal and commercial projects.
