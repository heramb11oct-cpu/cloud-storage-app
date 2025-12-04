# Cloud Storage App

A modern cloud storage application built with React, TypeScript, and Supabase.

## Features

- 🔐 User authentication (email/password)
- 📁 File upload with drag & drop
- 💾 Secure cloud storage
- 📥 File download
- 🗑️ File deletion
- 📱 Responsive design
- 🎨 Modern UI with Tailwind CSS

## Tech Stack

- **Frontend**: React 18, TypeScript, Vite
- **Backend**: Supabase (PostgreSQL, Storage, Authentication)
- **Styling**: Tailwind CSS, shadcn/ui
- **Routing**: React Router
- **Icons**: Lucide React

## Prerequisites

- Node.js 18+ installed
- Supabase account

## Getting Started

### 1. Clone the repository
```bash
git clone https://github.com/your-username/cloud-storage-app.git
cd cloud-storage-app
```

### 2. Install dependencies
```bash
npm install
```

### 3. Set up environment variables

Create a `.env` file in the root directory:
```env
VITE_SUPABASE_URL=your_supabase_project_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
```

Get these values from your Supabase project settings:
- Go to **Settings** → **API**
- Copy the **Project URL** and **anon public** key

### 4. Set up Supabase Database

Run this SQL in your Supabase SQL Editor:
```sql
-- Create files table
CREATE TABLE files (
  id UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id UUID REFERENCES auth.users(id) ON DELETE CASCADE,
  name TEXT NOT NULL,
  size BIGINT NOT NULL,
  mime_type TEXT NOT NULL,
  storage_path TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Enable Row Level Security
ALTER TABLE files ENABLE ROW LEVEL SECURITY;

-- Create policies
CREATE POLICY "Users can view their own files"
  ON files FOR SELECT
  USING (auth.uid() = user_id);

CREATE POLICY "Users can insert their own files"
  ON files FOR INSERT
  WITH CHECK (auth.uid() = user_id);

CREATE POLICY "Users can delete their own files"
  ON files FOR DELETE
  USING (auth.uid() = user_id);
```

### 5. Set up Supabase Storage

1. Create a storage bucket named `user-files` (private)
2. Add storage policies (see full setup guide)

### 6. Run the development server
```bash
npm run dev
```

Visit `http://localhost:5173`

## Project Structure
```
cloud-storage-app/
├── src/
│   ├── components/
│   │   ├── ui/              # shadcn/ui components
│   │   ├── FileUpload.tsx   # File upload component
│   │   └── FileCard.tsx     # File display component
│   ├── pages/
│   │   ├── Index.tsx        # Main dashboard
│   │   └── Auth.tsx         # Authentication page
│   ├── hooks/
│   │   └── use-toast.ts     # Toast notification hook
│   ├── integrations/
│   │   └── supabase/
│   │       └── client.ts    # Supabase client
│   ├── lib/
│   │   └── utils.ts         # Utility functions
│   ├── App.tsx              # Main app component
│   ├── main.tsx             # Entry point
│   └── index.css            # Global styles
├── .env                     # Environment variables (not in repo)
├── .gitignore              # Git ignore rules
├── package.json            # Dependencies
├── tailwind.config.js      # Tailwind configuration
├── tsconfig.json           # TypeScript configuration
└── vite.config.ts          # Vite configuration
```

## Building for Production
```bash
npm run build
```

The build output will be in the `dist/` folder.

## Deployment

You can deploy this app to:
- **Vercel** (recommended)
- **Netlify**
- **GitHub Pages**

Make sure to add your environment variables in the deployment platform.

## License

MIT

## Author

Heramb Milind Pal
