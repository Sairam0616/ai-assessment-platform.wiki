<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>AI-Assessment Platform Wiki</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            background-color: #f9f9f9;
            color: #333;
            line-height: 1.6;
            padding: 20px;
            margin: 0;
        }

        h1, h2, h3, h4 {
            color: #333;
        }

        h1 {
            font-size: 2.5rem;
            text-align: center;
            margin-bottom: 20px;
        }

        h2 {
            font-size: 2rem;
            border-bottom: 2px solid #333;
            padding-bottom: 5px;
            margin-top: 30px;
        }

        h3 {
            font-size: 1.5rem;
            margin-top: 20px;
        }

        h4 {
            font-size: 1.2rem;
            margin-top: 15px;
        }

        p {
            margin: 10px 0;
        }

        ul {
            margin: 10px 0 20px 20px;
        }

        ul li {
            margin-bottom: 10px;
        }

        a {
            color: #007bff;
            text-decoration: none;
        }

        a:hover {
            text-decoration: underline;
        }

        .code-block {
            background-color: #f4f4f4;
            border: 1px solid #ddd;
            padding: 10px;
            border-radius: 5px;
            font-family: 'Courier New', Courier, monospace;
            font-size: 0.9rem;
            overflow-x: auto;
        }

        .table-of-contents {
            border-left: 4px solid #333;
            padding-left: 15px;
            margin-bottom: 20px;
        }

        .system-architecture img {
            max-width: 100%;
            height: auto;
            display: block;
            margin: 0 auto 20px;
        }
    </style>
</head>
<body>

<h1>AI-Assessment Platform Wiki</h1>

<h2>Overview</h2>
<p>The AI-Assessment Platform is a scalable and secure web application designed to facilitate AI-driven assessments. The platform allows different user roles, such as candidates, educators, and administrators, to interact with a dynamic and user-friendly interface. The system supports user authentication, assessment creation and management, and personalized content delivery, enhanced by the integration of a vector database for advanced similarity searches.</p>

<div class="table-of-contents">
    <h3>Table of Contents</h3>
    <ul>
        <li><a href="#overview">Overview</a></li>
        <li><a href="#architecture">Architecture</a></li>
        <li><a href="#functional-architecture">Functional Architecture</a></li>
        <li><a href="#technology-stack">Technology Stack</a></li>
        <li><a href="#setup-instructions">Setup Instructions</a></li>
        <li><a href="#api-documentation">API Documentation</a></li>
        <li><a href="#contributing">Contributing</a></li>
        <li><a href="#license">License</a></li>
    </ul>
</div>

<h2 id="architecture">Architecture</h2>

<div class="system-architecture">
    <h3>System Architecture Diagram</h3>
    <p><img src="link_to_system_architecture_diagram.png" alt="System Architecture Diagram"></p>
    <p>The system architecture of the AI-Assessment Platform is composed of several key components:</p>
    <ul>
        <li><strong>Frontend:</strong> Built using Next.js and Tailwind CSS, it handles the user interface, including login/register pages, role-specific dashboards, and assessment interfaces.</li>
        <li><strong>API Gateway:</strong> Acts as an intermediary between the frontend and backend, managing API requests and routing them to appropriate services.</li>
        <li><strong>Backend:</strong> Powered by FastAPI, it includes services for authentication, user management, and assessment management.</li>
        <li><strong>Database:</strong> MongoDB is used for storing user profiles, assessments, and results, while a vector database (e.g., Pinecone or Milvus) is employed for advanced similarity searches and recommendations.</li>
        <li><strong>Security:</strong> The platform uses JWT tokens for secure user authentication and role-based access control.</li>
    </ul>
</div>

<h2 id="functional-architecture">Functional Architecture</h2>
<p>The functional architecture outlines how the system components interact to deliver a seamless user experience. Users begin by interacting with the frontend, where they can log in, register, and access role-specific dashboards. The frontend communicates with the API Gateway to route requests to the appropriate backend services. The Authentication Service verifies user credentials and generates JWT tokens for secure access. The Assessment Management Service allows educators to create assessments and candidates to submit responses. The User Management Service manages user profiles and role assignments. Data storage is managed through MongoDB, while the vector database enhances the platform's ability to provide personalized content and suggestions.</p>

<h2 id="technology-stack">Technology Stack</h2>
<ul>
    <li><strong>Frontend:</strong> Next.js, Tailwind CSS, TypeScript</li>
    <li><strong>Backend:</strong> FastAPI, Python, MongoDB, JWT for authentication</li>
    <li><strong>Vector Database:</strong> Pinecone or Milvus (for advanced similarity search)</li>
    <li><strong>Deployment:</strong> Docker, Uvicorn</li>
</ul>

<h2 id="setup-instructions">Setup Instructions</h2>

<h3>1. Clone the Repository</h3>
<div class="code-block">
<pre>
git clone https://github.com/your-username/ai-assessment-platform.git
cd ai-assessment-platform
</pre>
</div>

<h3>2. Backend Setup</h3>
<ul>
    <li>Navigate to the <code>backend</code> directory.</li>
    <li>Create a virtual environment and activate it:
        <div class="code-block">
<pre>
python3 -m venv venv
source venv/bin/activate
</pre>
        </div>
    </li>
    <li>Install dependencies using Poetry:
        <div class="code-block">
<pre>
poetry install
</pre>
        </div>
    </li>
    <li>Run the FastAPI server:
        <div class="code-block">
<pre>
uvicorn app.main:app --reload
</pre>
        </div>
    </li>
</ul>

<h3>3. Frontend Setup</h3>
<ul>
    <li>Navigate to the <code>frontend</code> directory.</li>
    <li>Install dependencies:
        <div class="code-block">
<pre>
npm install
</pre>
        </div>
    </li>
    <li>Run the Next.js development server:
        <div class="code-block">
<pre>
npm run dev
</pre>
        </div>
    </li>
</ul>

<h3>4. Database Setup</h3>
<p>Ensure MongoDB is running locally or use a cloud-based MongoDB instance. Create necessary collections and indexes as defined in the backend setup.</p>

<h2 id="api-documentation">API Documentation</h2>
<p>The API documentation provides detailed information on the available endpoints, request/response formats, and authentication methods. You can access the live API documentation at <code>/docs</code> when the FastAPI server is running.</p>

<h2 id="contributing">Contributing</h2>
<p>We welcome contributions to the AI-Assessment Platform! Please read our <a href="link_to_contributing_guide">Contributing Guide</a> to learn how you can help.</p>

<h2 id="license">License</h2>
<p>This project is licensed under the MIT License - see the <a href="link_to_license">LICENSE</a> file for details.</p>

</body>
</html>

