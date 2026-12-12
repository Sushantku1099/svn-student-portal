<h1 align="center">SVN Student Registration Portal</h1>

<h3 align="center">Student enrollment, fee payments, and admin review for SVN Infra &amp; Solar</h3>

<p align="center">
  <img alt="Next.js 16" src="https://img.shields.io/badge/Next.js-16-000000?style=flat-square&amp;logo=nextdotjs&amp;logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white">
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-00684A?style=flat-square&amp;logo=mongodb&amp;logoColor=white">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/Tailwind_CSS-087EA4?style=flat-square&amp;logo=tailwindcss&amp;logoColor=white">
  <img alt="Razorpay" src="https://img.shields.io/badge/Razorpay-1B4DED?style=flat-square&amp;logo=razorpay&amp;logoColor=white">
</p>

<p align="center">
  <a href="#app-preview">App preview</a> ·
  <a href="#registration-workflow">Registration workflow</a> ·
  <a href="#run-locally">Quick start</a> ·
  <a href="#vercel-deployment">Vercel deployment</a>
</p>

Students can register for training, pay online or submit a QR payment for review, and track their registration using the confirmation ID and mobile number. Staff can review payments, manage enrollment settings, and export student records to Excel.

## App preview

[![SVN Student Registration Portal homepage with enrollment status, fee, and registration links](docs/showcase/portal-home.webp)](docs/showcase/portal-home.webp)

*Screenshots from the app running locally with a fresh database and blank forms.*

| Student registration | Payment status lookup |
| :---: | :---: |
| [![Student registration form with personal and college fields and payment options](docs/showcase/registration.webp)](docs/showcase/registration.webp) | [![Registration status form with registration ID and mobile number fields](docs/showcase/payment-status.webp)](docs/showcase/payment-status.webp) |

## Registration workflow

| Path | What happens |
| --- | --- |
| **Razorpay Checkout** | The app creates an order and verifies the payment signature on the server. Successful verification creates a registration with status `Verified`. |
| **Manual QR payment** | The student enters a UTR or transaction ID and uploads a receipt. The registration stays `Pending` until an admin verifies or rejects it. |
| **Status and notifications** | Students use their registration ID and mobile number to look up the result. Configured SMTP sends updates for submissions, approvals, and rejections. |
| **Admin dashboard** | Staff can filter and edit registrations, review payment proof, export Excel, and update the registration fee, QR code, enrollment availability, and certificate verification link. |

## Run locally

Use Node.js 24 and a local MongoDB instance or an accessible Atlas cluster.

```sh
git clone https://github.com/Sushantku1099/svn-student-portal.git
cd svn-student-portal
npm ci
cp .env.example .env.local
```

Configure `MONGODB_URI` and replace the example `JWT_SECRET`. Set a unique `ADMIN_USERNAME` and strong `ADMIN_PASSWORD` before running the admin seed. Set `CERTIFICATE_VERIFY_URL` to your verification service if you use that feature.

```sh
npm run seed:admin
npm run dev
```

[Open the local portal](http://localhost:3000) · [Admin sign-in](http://localhost:3000/admin/login) · [Payment status](http://localhost:3000/status)

The seed upserts the configured admin account and sets its password. Run it against the database you intend to initialize.

<details>
<summary>Environment variables and integrations</summary>

| Capability | Configuration |
| --- | --- |
| Database | `MONGODB_URI` |
| Admin sign-in | `JWT_SECRET`, optional `JWT_EXPIRES_IN` |
| Admin seed | `ADMIN_USERNAME`, `ADMIN_PASSWORD`, optional `CERTIFICATE_VERIFY_URL` |
| Razorpay Checkout | `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`. Use Razorpay test credentials for local checkout testing. |
| Cloudinary uploads | `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET`, optional `MAX_UPLOAD_MB` |
| Email | `SMTP_HOST`, `SMTP_USER`, `SMTP_PASS`, optional `SMTP_PORT`, `SMTP_SECURE`, `SMTP_FROM` |

Keep credentials in `.env.local` or the hosting environment. Local QR and payment-proof uploads fall back to `public/uploads` when Cloudinary is unconfigured. Use Cloudinary for persistent uploads on Vercel. [Environment template](.env.example)

</details>

<details>
<summary>Source layout and routes</summary>

| Path | Responsibility |
| --- | --- |
| [`src/app`](src/app) | Pages and Next.js Route Handlers |
| [`src/app/api/payment`](src/app/api/payment) | Razorpay order creation and payment verification |
| [`src/app/api/admin`](src/app/api/admin) | Authentication, payment review, student management, settings, and export |
| [`src/lib`](src/lib) and [`src/models`](src/models) | Mongoose persistence, validation, JWT sessions, uploads, and email |
| [`scripts/seed-admin.mjs`](scripts/seed-admin.mjs) | Initialize an admin account and default portal settings |

Public routes include `/register` and `/status`. The public API includes `GET /api/settings`, `POST /api/register` for manual payments, and `POST /api/status` for lookups. Admins sign in at `/admin/login`.

</details>

## Vercel deployment

The production domain is [svn-infra-workshop.vercel.app](https://svn-infra-workshop.vercel.app). **Service status, 12 December 2026.** Vercel reports a ready deployment. The homepage and `/api/settings` return HTTP 500 because the runtime cannot connect to MongoDB Atlas. The older `svn-student-portal.vercel.app` and `svn-student-portal-noln.vercel.app` URLs return `DEPLOYMENT_NOT_FOUND`.

Connect the repository's `main` branch using the Next.js preset and Node.js 24. Set the production environment variables for your enabled integrations. If `/api/settings` fails, check the production MongoDB URI, Atlas cluster health, and the Atlas IP access list for the deployed app. After restoring connectivity, verify that both the homepage and `/api/settings` return HTTP 200. [Atlas connection troubleshooting](https://www.mongodb.com/docs/atlas/troubleshoot-connection/)

## Verification

```sh
npm run build
npm run type-check
```

For a local smoke check, open the homepage, registration and status pages, then request `GET /api/settings`. The settings endpoint needs a reachable MongoDB database.
