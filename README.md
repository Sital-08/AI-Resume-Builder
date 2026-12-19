# AI Resume Builder

An AI-powered resume builder with React, Vite, Node.js, Express, and MongoDB. Create, edit, and download professional resumes with AI enhancement features.

## Features

- **Authentication**: Register, login, and session management with JWT
- **Resume Builder**: Add personal info, professional summary, experience, education, projects, and skills
- **AI Enhancement**: AI-powered professional summary and job description enhancement (OpenAI/Gemini)
- **PDF Upload**: Extract text from existing PDF resumes and convert to editable data
- **Templates**: Multiple resume templates (Classic, Modern, Minimal, Minimal Image)
- **Customization**: Accent color picker and template selector
- **Public/Private**: Toggle resume visibility and share public preview links
- **Download**: Print/save resume as PDF
- **Image Upload**: Profile picture upload with optional background removal via ImageKit

## Tech Stack

### Client
- React 19 + Vite
- Tailwind CSS v4
- Redux Toolkit
- React Router DOM
- Axios
- react-hot-toast
- lucide-react
- react-pdftotext

### Server
- Node.js + Express
- MongoDB + Mongoose
- JWT authentication
- bcrypt password hashing
- Multer (file uploads)
- ImageKit (image storage)
- OpenAI SDK (AI features)

## Project Structure

```
resume-builder/
├── client/                 # Frontend (React + Vite)
│   ├── src/
│   │   ├── app/            # Redux store & slices
│   │   ├── assets/         # Static assets & dummy data
│   │   ├── components/     # Reusable UI components
│   │   ├── configs/        # API config
│   │   ├── pages/          # Page components
│   │   ├── index.css       # Tailwind + global styles
│   │   ├── App.jsx         # Routing
│   │   └── main.jsx        # Entry point
│   ├── index.html
│   ├── package.json
│   └── vite.config.js
├── server/                 # Backend (Node + Express)
│   ├── configs/            # DB, AI, ImageKit, Multer configs
│   ├── controllers/        # Route controllers
│   ├── middlewares/        # Auth middleware
│   │   └── authMiddleware.js
│   ├── models/             # Mongoose models (User, Resume)
│   ├── routes/             # API routes
│   │   ├── aiRoutes.js
│   │   ├── resumeRoutes.js
│   │   └── userRoutes.js
│   ├── server.js           # Entry point
│   ├── .env                # Environment variables
│   └── package.json
├── .gitignore
└── README.md
```

## API Endpoints

### Users
| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/api/users/register` | Register new user | No |
| POST | `/api/users/login` | Login user | No |
| GET | `/api/users/data` | Get user profile | Yes |
| GET | `/api/users/resumes` | Get user's resumes | Yes |

### Resumes
| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/api/resumes/create` | Create new resume | Yes |
| PUT | `/api/resumes/update` | Update resume (+ image) | Yes |
| DELETE | `/api/resumes/delete/:resumeId` | Delete resume | Yes |
| GET | `/api/resumes/get/:resumeId` | Get resume by ID | Yes |
| GET | `/api/resumes/public/:resumeId` | Get public resume | No |

### AI
| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| POST | `/api/ai/enhance-pro-sum` | Enhance professional summary | Yes |
| POST | `/api/ai/enhance-job-desc` | Enhance job description | Yes |
| POST | `/api/ai/upload-resume` | Extract data from PDF resume | Yes |

## Installation

### Prerequisites
- Node.js (v18+)
- MongoDB database (Atlas or local)
- ImageKit account (for image uploads)
- OpenAI API key or compatible provider (for AI features)

### 1. Clone the repository

```bash
git clone https://github.com/Sital-08/AI-Resume-Builder.git
cd AI-Resume-Builder
```

### 2. Server setup

```bash
cd server
npm install
```

Create `server/.env`:

```env
PORT=3000
JWT_SECRET=your_jwt_secret
MONGODB_URI=mongodb+srv://<user>:<pass>@cluster.mongodb.net/
IMAGEKIT_PUBLIC_KEY=your_imagekit_public_key
IMAGEKIT_PRIVATE_KEY=your_imagekit_private_key
IMAGEKIT_URL_ENDPOINT=https://ik.imagekit.io/your_url_endpoint
OPENAI_API_KEY=your_openai_key
OPENAI_BASE_URL=https://generativelanguage.googleapis.com/v1beta/openai/
OPENAI_MODEL=gemini-2.5-flash
```

Start the server:

```bash
npm start        # or npm run server for nodemon
```

Server runs on `http://localhost:3000`

### 3. Client setup

```bash
cd client
npm install
```

Create `client/.env`:

```env
VITE_BASE_URL="http://localhost:3000"
```

Start the client:

```bash
npm run dev
```

Client runs on `http://localhost:5173`

## Usage

1. **Register/Login** at the homepage
2. **Create a resume** from the Dashboard or upload an existing PDF
3. **Edit sections** — Personal Info, Summary, Experience, Education, Projects, Skills
4. **Enhance with AI** — use the AI Enhance button for summaries and job descriptions
5. **Customize** — pick a template and accent color
6. **Toggle visibility** — make your resume public to generate a shareable link
7. **Download** — print to PDF from the builder or preview page

## Environment Variables

| Variable | Description | Required |
|----------|-------------|----------|
| `JWT_SECRET` | Secret for signing JWT tokens | Yes |
| `MONGODB_URI` | MongoDB connection string | Yes |
| `IMAGEKIT_PUBLIC_KEY` | ImageKit public key | Yes (for uploads) |
| `IMAGEKIT_PRIVATE_KEY` | ImageKit private key | Yes (for uploads) |
| `IMAGEKIT_URL_ENDPOINT` | ImageKit URL endpoint | Yes (for uploads) |
| `OPENAI_API_KEY` | OpenAI API key | Yes (for AI features) |
| `OPENAI_BASE_URL` | AI provider base URL | Yes |
| `OPENAI_MODEL` | AI model name | Yes |
| `VITE_BASE_URL` | Client API base URL | Yes |

## Scripts

### Client (`client/`)
- `npm run dev` — Start development server
- `npm run build` — Build for production
- `npm run lint` — Run ESLint
- `npm run preview` — Preview production build

### Server (`server/`)
- `npm start` — Start production server
- `npm run server` — Start with nodemon (development)

## License

ISC
