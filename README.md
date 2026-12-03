# Portfolio

Personal portfolio of Fabiano Rong, front-end developer moving into full stack. Live at [fabianorong.vercel.app](https://fabianorong.vercel.app/).

[![Portfolio home page: photo, intro and contact buttons](docs/home.png)](https://fabianorong.vercel.app/)

## What it has

- Single page with sections: intro, about, projects, skills, experience (timeline) and contact.
- Contact form that sends me an email through a Next.js server action and [Resend](https://resend.com), with server-side validation of the fields.
- Scroll animations with Framer Motion.

## Stack

Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS, Framer Motion, React Email, Resend. Deployed on Vercel.

## Running locally

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The contact form needs a `RESEND_API_KEY` environment variable in `.env.local`. Without it the page works and the form shows an error message.

## Structure

- `app/`: layout and the single page.
- `components/`: one component per section.
- `actions/sendEmail.ts`: server action for the contact form.
- `email/`: email template.
- `lib/`: data, hooks and helpers.

## Notes

No automated tests yet. `npm run lint` runs the Next.js lint.
