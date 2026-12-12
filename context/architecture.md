# Architecture

- Next.js App Router serves React pages and Route Handlers from `src/app`. Shared logic is in `src/lib`.
- Mongoose stores students, admins, and settings in MongoDB. The homepage and `GET /api/settings` read those settings at request time.
- Admin authentication uses bcrypt password hashes and JWT sessions in an HTTP-only cookie.
- Razorpay creates payment orders and provides signatures for server-side verification. Staff handle manual QR reviews.
- Cloudinary stores uploads when configured. The local fallback writes to `public/uploads`. Nodemailer sends status messages through SMTP when configured.
- Production uses the Vercel Next.js preset, Node.js 24, and the `main` branch. The production alias is `svn-infra-workshop.vercel.app`.
