# RC Labs Wiki
Welcome to the RC Labs Wiki repository!
This project is a React-based application that features a frontend client and a Node.js backend. Based on the components present, it includes an attendance tracking system utilizing facial recognition (`@vladmandic/face-api`).
## Project Structure
The repository is organized into two main parts:
- `src/`: Contains the React frontend code (Components, Pages, Hooks, Context, etc.).
- `server/`: Contains the backend server code and the SQLite database (`attendance_db.sqlite`) for managing attendance.
## Prerequisites
- Node.js (v14 or higher recommended)
- npm (Node Package Manager)
## Installation & Setup
1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd "RC Labs Wiki"
   ```
2. **Install Frontend Dependencies:**
   Navigate to the root directory and install the React app dependencies:
   ```bash
   npm install
   ```
3. **Install Backend Dependencies:**
   Navigate to the `server` directory and install backend dependencies:
   ```bash
   cd server
   npm install
   ```
## Running the Application
To run the application locally, you will need to start both the frontend and the backend servers.
### Start the Backend Server
```bash
cd server
npm start # Or node index.js depending on the server's package.json
```
### Start the Frontend Application
In a new terminal window, navigate to the root directory and start the React app:
```bash
npm start
```
The application should now be running on `http://localhost:3000` (or another port if configured differently).
## Technologies Used
- **Frontend:** React, React Router, Axios, Lucide React, Face-API (for facial recognition)
- **Backend:** Node.js, SQLite (for database)
## Contributing
Please make sure to update tests as appropriate when making changes or adding new features.
