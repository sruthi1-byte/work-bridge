# WORK BRIDGE 🌉
### Local Work. Trusted People. Simple Access.

WORK BRIDGE is an India-focused local employment platform that connects workers with employers looking for nearby skilled and semi-skilled workers. It aims to make employment opportunities accessible through a simple, multilingual, and user-friendly digital platform.

## 🚀 Key Features

- **Worker Portal:** Workers can register, explore nearby job opportunities, apply for jobs, and track their work.
- **Employer Portal:** Employers can post job opportunities, review applications, and manage workers.
- **13 Indian Languages:** Supports English, Telugu, Hindi, Tamil, Kannada, Malayalam, Marathi, Bengali, Gujarati, Punjabi, Odia, Assamese, and Urdu.
- **Voice Assistance:** Voice-based job searching and speech-based reading of job information.
- **Smart Job Matching:** Matches workers with jobs based on skills, distance, wages, availability, and job duration.
- **Identity Verification:** Supports identity verification to improve platform trust.
- **Skill Verification:** Allows workers to demonstrate their skills without making formal certificates mandatory.
- **Work Tracking:** Tracks the complete job lifecycle, from application and acceptance to completion and payment confirmation.
- **Admin Portal:** Provides tools for verification management, dispute resolution, and platform monitoring.

## 🛠️ Tech Stack

- **Frontend:** React.js, TypeScript, Tailwind CSS, Vite
- **Backend:** Python, FastAPI
- **State Management:** Zustand
- **UI Components:** Radix UI
- **Icons:** Lucide React
- **API Communication:** REST APIs
- **Additional Tools:** Docker, Firebase configuration

## 📁 Project Structure

```text
work-bridge/
│
├── src/
│   ├── components/
│   │   ├── admin/
│   │   ├── employer/
│   │   ├── worker/
│   │   ├── onboarding/
│   │   ├── assistant/
│   │   ├── trust/
│   │   └── ui/
│   │
│   ├── features/
│   ├── data/
│   ├── lib/
│   ├── store/
│   └── App.tsx
│
├── main.py
├── platform_app.py
├── assistant_client.py
├── connector_client.py
├── package.json
├── requirements.txt
├── Dockerfile
└── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

- Node.js (18 or later)
- npm
- Python 3.10 or later

### 1. Clone the Repository

```bash
git clone https://github.com/YOUR_USERNAME/work-bridge.git
```

### 2. Navigate to the Project

```bash
cd work-bridge
```

### 3. Install Frontend Dependencies

```bash
npm install
```

### 4. Start the Frontend

```bash
npm run dev
```

Open your browser and visit:

http://localhost:5173

### 5. Build for Production

```bash
npm run build
```

The production-ready frontend files will be generated in the `dist` folder.

### Backend Configuration

The project includes a FastAPI backend for platform integrations and assistant functionality.

Install Python dependencies:

```bash
pip install -r requirements.txt
```

Configure the required platform environment variables using `.env.local.example` as a reference. Never commit actual API keys or secrets.

The complete local backend setup also depends on the platform connector and assistant services configured for this project.

## 👥 Demo Profiles

The application includes demonstration profiles for:

- **Worker:** Ramesh Kumar
- **Employer:** Venkat Rao
- **Administrator:** Trust and Safety Management Portal

## 🎯 Project Objective

To bridge the gap between local workers and employment opportunities by providing an accessible, transparent, and technology-driven employment platform.

## 📄 License

MIT License.
