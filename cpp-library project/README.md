# C++ Library Management System

A simple console-based library management system written in C++. This project allows users to manage books, borrow and return them, and search for books with a user-friendly interface.

## Features

- **User Authentication**: Login/logout system using credentials stored in `user.txt`.
- **Book Management**:
  - Add new books with a title and number of copies.
  - View all books in a formatted table, showing ID, title, status (available/borrowed), and copies.
  - Each book has a unique auto-incremented ID.
- **Borrow Books**:
  - Search for books by title (case-insensitive).
  - Borrow books by selecting their ID from the search results.
  - Status and count are updated automatically.
- **Return Books**:
  - Return books by selecting their ID from the list.
  - Count is incremented accordingly.
- **Search Books**:
  - Case-insensitive search by title.
  - Shows all matching books, including borrowed ones.
- **Console UI Enhancements**:
  - Colored status indicators (green for available, yellow for borrowed).
  - Clear menu and prompts for easy navigation.

## File Structure

- `main.cpp` — Main source code for the application.
- `books.txt` — Stores book data in the format: `ID|Title|Count`.
- `user.txt` — Stores user credentials and login status.

## How to Run

1. Compile the program:
   ```sh
   g++ -std=c++11 main.cpp -o main.exe
   ```
2. Run the executable:
   ```sh
   ./main.exe
   ```

## Usage

- On startup, login with your credentials.
- Use the menu to view, add, borrow, return, or search for books.
- When borrowing or searching, enter a search term to filter books, then select by ID.
- All changes are saved to `books.txt` automatically.

## Customization & Extensibility

- You can add more features, such as tracking users who borrowed books, due dates, or admin controls.
- For advanced UI, consider using libraries like ncurses or porting to a GUI framework.

## License

This project is open source and free to use for educational purposes.
