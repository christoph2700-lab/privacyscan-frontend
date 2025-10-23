
# PrivacyScan Frontend

A Next.js application for privacy data scanning and GDPR data removal service.

## Features

- Modern, responsive UI built with Next.js and Tailwind CSS
- Privacy data scanning form
- Real-time scan results display
- DSAR (Data Subject Access Request) letter generation
- Broker detection with likelihood scores

## Getting Started

### Prerequisites

- Node.js 18.x or higher
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone https://github.com/christoph2700-lab/privacyscan-frontend.git
cd privacyscan-frontend
```

2. Install dependencies:
```bash
npm install
```

3. Create a `.env` file based on `.env.example`:
```bash
cp .env.example .env
```

4. Update the `.env` file with your backend API URL:
```
NEXT_PUBLIC_API_URL=http://localhost:5000
```

### Running the Application

Development mode:
```bash
npm run dev
```

Production build:
```bash
npm run build
npm start
```

The application will be available at [http://localhost:3000](http://localhost:3000)

## Environment Variables

- `NEXT_PUBLIC_API_URL`: Backend API URL for privacy scanning service
  - **Local Development**: `http://localhost:5000`
  - **Production**: `https://privacyscan-backend.onrender.com`

## Deployment

For deployment instructions, especially for Vercel, see **[DEPLOYMENT.md](./DEPLOYMENT.md)**.

⚠️ **Important**: Make sure to set the `NEXT_PUBLIC_API_URL` environment variable in Vercel before deploying!

## Usage

1. Fill in the privacy scan form with your personal information
2. Submit the form to initiate a scan
3. View scan results showing which data brokers may have your information
4. Click on "Generate DSAR Letter" links to create removal requests

## Technology Stack

- **Framework**: Next.js 14
- **Styling**: Tailwind CSS
- **React**: 18.2.x

## License

MIT
