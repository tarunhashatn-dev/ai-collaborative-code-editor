AI-Powered Collaborative Code Editor

Intelligent Coding | AI Assistance | Real-Time Collaboration

An AI-powered collaborative code editor designed to provide an interactive programming environment where developers can write, edit, understand, debug, and collaborate on source code with the support of Artificial Intelligence.

---

1. Project Overview

The AI-Powered Collaborative Code Editor is a web-based application developed to improve the programming experience through artificial intelligence and real-time collaboration.

Traditional programming environments generally focus on individual coding activities. Developers working in teams often need separate communication platforms, code-sharing tools, and debugging assistance.

To address these challenges, this project integrates an online code editor, AI-powered coding assistance, shared coding rooms, participant presence, and real-time team chat into a single platform.

The system allows multiple authenticated users to join a common coding workspace, collaborate on programming tasks, exchange messages, and receive AI-based explanations and suggestions.

The AI assistant supports four major operations: code explanation, debugging assistance, code improvement, and code generation.

2. Problem Statement

Developers and students face several challenges while working on programming projects:

- Difficulty understanding complex programming code.
- Time-consuming debugging and error identification.
- Lack of a common collaborative coding environment.
- Difficulty sharing code and communicating with team members.
- Need to switch between different applications for coding and communication.
- Limited access to intelligent programming assistance.

Therefore, an integrated collaborative coding platform with AI assistance is proposed to simplify programming activities and improve development productivity.

3. Project Objectives

1. To develop a web-based collaborative code editor.
2. To integrate AI-powered coding assistance.
3. To provide a shared coding environment for multiple users.
4. To implement real-time code synchronization using Socket.IO.
5. To provide room-based team communication.
6. To support AI-based code explanation and debugging.
7. To implement secure user registration and login.
8. To store user accounts and coding room information in MongoDB.
9. To improve programming productivity and teamwork.

4. Key Features

4.1 Online Code Editor

- Provides an interactive programming interface.
- Uses Monaco Editor for code editing.
- Supports JavaScript, Python, and Java syntax modes.

4.2 AI Copilot

- Provides intelligent programming assistance.
- Explains selected source code.
- Identifies potential programming errors.
- Suggests improvements to existing code.
- Generates code based on user instructions.

4.3 Real-Time Collaboration

- Allows users to create and join coding rooms.
- Synchronizes code changes between room participants.
- Displays active participant information.
- Uses Socket.IO for real-time communication.

4.4 Team Chat

- Provides communication between coding room participants.
- Allows users to send messages.
- Displays messages within the shared coding room.

4.5 User Authentication

- Supports user registration and login.
- Uses JSON Web Tokens (JWT) for authentication.
- Uses bcryptjs for password hashing.

4.6 Code Storage

- Stores coding room information in MongoDB.
- Supports saving and loading room code.
- Stores programming language information.

4.7 AI Code Assistance Operations

The AI assistant provides four operations:

Operation| Description
Explain| Explains the supplied source code
Debug| Identifies possible bugs and suggests corrections
Improve| Suggests code readability and performance improvements
Generate| Generates code based on user requirements

5. Technologies Used

Frontend Technologies

- React.js – Building the user interface.
- JavaScript – Frontend programming.
- HTML5 – Structuring web pages.
- CSS3 – Styling the application.
- Vite – Frontend development and build tool.
- Monaco Editor – Interactive code editing.
- Axios – HTTP communication with backend services.
- Socket.IO Client – Real-time communication.

Backend Technologies

- Node.js – JavaScript runtime environment.
- Express.js – Backend web framework.
- Socket.IO – Real-time communication.
- Mongoose – MongoDB object modelling.
- JWT – User authentication.
- bcryptjs – Password hashing.
- Axios – Communication with the AI service.

AI Technologies

- Python – AI service programming.
- FastAPI – AI service framework.
- OpenAI API – AI-powered programming assistance.
- OpenAI Responses API – Processing AI requests.
- Uvicorn – Running the Python API service.
- Pydantic – Request data validation.

Database

- MongoDB – Storing user and coding room information.
- Mongoose – Database schema and model management.

Development Tools

- Visual Studio Code
- Git
- GitHub
- Node.js and npm
- Python and pip
- Google Chrome

6. System Architecture

The system is divided into five major layers.

1. Presentation Layer

Provides the user interface through React.js and Monaco Editor.

2. Application Layer

Uses Node.js and Express.js to process application requests, authentication, and room management.

3. Real-Time Communication Layer

Uses Socket.IO to synchronize code changes, manage participant presence, and support team chat.

4. AI Assistance Layer

Uses Python FastAPI and the OpenAI Responses API to perform code explanation, debugging, improvement, and generation.

5. Database Layer

Uses MongoDB to store user information and coding room data.

System Architecture Diagram

          USERS / TEAM MEMBERS
                   |
                   v
          REACT.JS FRONTEND
                   |
          +--------+--------+
          |                 |
          v                 v
     CODE EDITOR       TEAM CHAT
     MONACO EDITOR     SOCKET.IO
          |                 |
          +--------+--------+
                   |
                   v
          NODE.JS BACKEND
           EXPRESS.JS
                   |
          +--------+--------+
          |                 |
          v                 v
      MONGODB           PYTHON AI
      DATABASE          FASTAPI
                            |
                            v
                       OPENAI API
                            |
                            v
                    AI ASSISTANCE

7. Project Workflow

1. User opens the web application.
2. User registers or logs into the platform.
3. User creates a collaborative coding room.
4. Other team members join the room.
5. Users write and edit code using Monaco Editor.
6. Code changes are synchronized using Socket.IO.
7. Users communicate through the team chat.
8. Users request AI assistance.
9. The AI service processes the request using the OpenAI API.
10. AI-generated explanations, debugging suggestions, improvements, or code are returned to the application.
11. Coding room information can be saved and loaded using MongoDB.

8. Repository Contents

File / Folder| Description
README.md| Project documentation
client/| React frontend application
client/src/App.jsx| Main application interface
client/src/main.jsx| Frontend entry point
client/src/style.css| Application styling
client/vite.config.js| Vite configuration
client/package.json| Frontend dependencies
server/| Node.js backend application
server/src/index.js| Express server and Socket.IO implementation
server/src/models.js| MongoDB database models
server/src/middleware.js| JWT authentication middleware
server/package.json| Backend dependencies
ai-service/| Python AI assistance service
ai-service/app.py| FastAPI and OpenAI integration
ai-service/requirements.txt| Python dependencies
server/.env.example| Backend configuration example
ai-service/.env.example| AI service configuration example
.gitignore| Git ignored files configuration

9. Hardware Requirements

- Computer or Laptop.
- Minimum 4 GB RAM.
- Dual-core or higher processor.
- Internet connection.
- Keyboard and mouse.

10. Software Requirements

- Operating System: Windows, Linux or macOS.
- Frontend Environment: Node.js and npm.
- Backend Environment: Node.js.
- AI Environment: Python 3.10 or higher.
- Database: MongoDB Community Edition or MongoDB Atlas.
- Code Editor: Visual Studio Code.
- Browser: Google Chrome or another modern web browser.

11. Installation and Execution

Step 1: Download the Project

Clone the GitHub repository:

git clone YOUR_GITHUB_REPOSITORY_URL

Open the project folder:

cd ai-collaborative-code-editor

Step 2: Configure the Backend

cd server
npm install

Create a ".env" file using ".env.example" and configure MongoDB, JWT secret, frontend origin, and AI service URL.

Start the backend:

npm run dev

Backend runs on:

"http://localhost:5000"

Step 3: Configure the AI Service

Open another terminal:

cd ai-service

Create a Python virtual environment:

python -m venv .venv

Activate the environment on Windows:

.venv\Scripts\activate

Install dependencies:

pip install -r requirements.txt

Create ".env" from ".env.example" and configure your OpenAI API key.

Start the AI service:

uvicorn app:app --reload --port 8000

AI service runs on:

"http://localhost:8000"

Step 4: Configure the Frontend

Open another terminal:

cd client
npm install
npm run dev

Frontend runs on:

"http://localhost:5173"

Step 5: Access the Application

Open Google Chrome and visit:

"http://localhost:5173"

Register an account and start using the collaborative coding platform.

12. Database Design

The application uses MongoDB with Mongoose models.

User Collection

Stores:

- User name.
- Email address.
- Hashed password.
- Account creation and update timestamps.

Room Collection

Stores:

- Coding room name.
- Room owner.
- Source code.
- Programming language.
- Room creation and update timestamps.

13. API Endpoints

Method| Endpoint| Purpose
POST| /api/auth/register| User registration
POST| /api/auth/login| User login
POST| /api/rooms| Create coding room
GET| /api/rooms/:id| Retrieve coding room
PUT| /api/rooms/:id| Save room code
POST| /api/ai/assist| Request AI assistance
GET| /api/health| Backend health check

14. Security Features

- JWT-based authentication.
- Password hashing using bcryptjs.
- Protected API routes.
- Input validation for AI requests.
- Environment variables for secret configuration.
- Authenticated Socket.IO connections.

15. Current Project Limitations

- Code execution is not enabled in the current implementation.
- Collaborative editing uses whole-document synchronization with last-write-wins behaviour.
- Advanced simultaneous editing conflict resolution is not implemented.
- Production deployment and additional security hardening are future requirements.

16. Future Enhancements

- Integrate secure code execution using Judge0 or isolated Docker workers.
- Implement advanced collaborative editing using Yjs.
- Add support for more programming languages.
- Improve AI debugging and code generation.
- Add project file management.
- Implement version history.
- Add advanced user permissions.
- Deploy the application on a cloud platform.

17. Project Status

Academic engineering project – AI-Powered Collaborative Code Editor.

The current implementation includes frontend code editing, backend authentication, collaborative coding rooms, real-time communication, MongoDB storage, and AI-powered coding assistance.

Further enhancements and testing can be carried out to improve the application.

18. Team Members

1. Likith H – 1AM23CI073
2. Shreyas V – 1AM23CI143
3. Sanjeev Naik – 1AM23CI131
4. Paul Davis – 1AM22CI017

19. Project Guide

Under the Guidance of

Prof. C Anul Kumar

Assistant Professor, Department of Computer Science and Engineering (Artificial Intelligence and Machine Learning).

20. Institution

AMC Engineering College, Bengaluru

Department of Computer Science and Engineering
Artificial Intelligence and Machine Learning (AIML).

21. Conclusion

The AI-Powered Collaborative Code Editor provides an integrated programming environment that combines artificial intelligence with real-time collaboration.

By integrating React.js, Node.js, Socket.IO, MongoDB, Python FastAPI, and the OpenAI API, the system supports collaborative code editing, AI-powered code assistance, and team communication.

The project aims to simplify programming activities, improve coding productivity, and provide an effective collaborative learning environment for students and developers.

---

Project: AI-Powered Collaborative Code Editor
Department: Computer Science and Engineering (AIML)
Institution: AMC Engineering College, Bengaluru
