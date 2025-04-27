# Interview-Buddy 🚀

An AI-powered interview preparation platform that helps job seekers practice and improve their interview skills through realistic mock interviews.

## Features ✨

- 🤖 AI-Powered Mock Interviews
- 🎥 Real-time Video Recording
- 📊 Performance Analytics
- 🎯 Role-Specific Questions
- 💡 Instant AI Feedback
- 📱 Responsive Design

## Tech Stack 🛠️

- **Frontend**: Next.js 14, React 18, TailwindCSS
- **Backend**: Next.js API Routes
- **Database**: Neon (PostgreSQL)
- **ORM**: Drizzle ORM
- **Authentication**: Clerk
- **AI Integration**: Google's Generative AI
- **Styling**: TailwindCSS, Radix UI

## Getting Started 🚀

1. Clone the repository:
```bash
git clone https://github.com/HOTHEAD01TH/interview-buddy.git
cd interview-buddy
```

2. Install dependencies:
```bash
npm install
```

3. Set up environment variables:
Create a `.env.local` file with the following variables:
```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=your_clerk_publishable_key
CLERK_SECRET_KEY=your_clerk_secret_key
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/dashboard
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/dashboard
DATABASE_URL=your_neon_database_url
GOOGLE_AI_API_KEY=your_google_ai_api_key
```

4. Run database migrations:
```bash
npm run db:generate
npm run db:push
```

5. Start the development server:
```bash
npm run dev
```

6. Open [http://localhost:3000](http://localhost:3000) in your browser.

## Database Management 🗄️

- Generate migrations: `npm run db:generate`
- Push migrations: `npm run db:push`
- View database: `npm run db:studio`

## Contributing 🤝

Contributions are welcome! Please feel free to submit a Pull Request.

## License 📝

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Author 👨‍💻

Made with ❤️ by [Zaid Adil](https://zaid.vercel.app)
