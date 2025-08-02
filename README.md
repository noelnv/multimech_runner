# MultiMech Runner 🚀

A web-based orchestration platform for managing and executing Multi-Mechanize load testing projects. Born from real-world performance testing needs, this tool provides a clean web interface for organizing, uploading, and managing your load test suites.

## What is this?

MultiMech Runner is a web2py application that serves as a centralized hub for Multi-Mechanize performance testing projects. Instead of juggling multiple test scripts and managing them via command line, this platform gives you:

- **📁 Project Management**: Upload and organize your Multi-Mechanize test projects as compressed archives
- **🌐 Web Interface**: User-friendly dashboard for viewing and managing test projects  
- **👥 Multi-User Support**: Built-in authentication system for team-based testing environments
- **📊 Centralized Storage**: Keep all your load test projects in one organized location

## The Story Behind It

Multi-Mechanize is a powerful Python framework for performance and load testing that runs concurrent scripts to generate synthetic load against web applications and services. While excellent for creating robust load tests, managing multiple test projects across different environments can become unwieldy.

This runner was developed to solve that exact problem - providing a simple web interface to upload, organize, and manage Multi-Mechanize test projects without the complexity of enterprise testing platforms.

## Tech Stack

- **Backend**: Python + web2py framework
- **Database**: SQLite (easily portable)
- **Frontend**: Bootstrap-based responsive UI
- **Authentication**: Built-in web2py auth system
- **File Storage**: Local filesystem with upload support

## Quick Start

Since this is a web2py application, you'll need the web2py framework to run it:

1. **Install web2py**: Download from [web2py.com](http://web2py.com)
2. **Deploy the app**: Place this project folder in web2py's `applications/` directory
3. **Start the server**:
   ```bash
   python web2py.py -a 'your_password' -i 127.0.0.1 -p 8000
   ```
4. **Access the interface**: Navigate to `http://localhost:8000/multimech_runner`

## Project Structure

```
multimech_runner/
├── controllers/          # Application logic and request handling
├── models/              # Database models and configuration  
├── views/               # HTML templates and UI components
├── static/              # CSS, JavaScript, and static assets
├── languages/           # Internationalization support
└── uploads/             # Stored test project archives
```

## Features

### Current Capabilities
- **Project Upload**: Upload Multi-Mechanize test projects as ZIP archives
- **Project Listing**: Browse all uploaded test projects in a clean interface
- **Project Management**: Edit project details, download archives, or remove old tests
- **User Authentication**: Secure access with registration and login functionality
- **Responsive Design**: Works seamlessly on desktop and mobile devices

### Roadmap Ideas
This is a foundational platform that could be extended with:
- Test execution orchestration
- Real-time test monitoring and progress tracking  
- Result aggregation and reporting
- Scheduled test runs
- Integration with CI/CD pipelines
- Test result visualization and analytics

## Use Cases

Perfect for teams or individuals who:
- Run regular performance tests across multiple applications
- Need to organize and share Multi-Mechanize test projects
- Want a simple alternative to heavy enterprise testing platforms
- Prefer web interfaces over command-line test management
- Need a centralized repository for load testing artifacts

## Why Multi-Mechanize?

Multi-Mechanize remains a solid choice for Python-based load testing because:
- **Simple**: Write test scripts in familiar Python
- **Flexible**: Test web apps, APIs, or any Python-accessible service
- **Lightweight**: Minimal overhead compared to GUI-heavy alternatives
- **Open Source**: No licensing costs or vendor lock-in

## Contributing

This project represents a practical solution to real testing workflow challenges. Whether you're extending functionality, improving the UI, or adding new features, contributions are welcome!

---

*Built with web2py for simplicity and Python for power. Perfect for teams who believe that good performance testing shouldn't require enterprise complexity.*