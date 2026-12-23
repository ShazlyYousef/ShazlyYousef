[← Shazly Youssef](https://github.com/ShazlyYousef) · Elno5ba

# Two requests, one exam attempt

A student double-clicks **Start exam**. Two requests reach the server before either one finishes. Both responses can look successful even if the system has created two attempts.

**The rule I tested** was that starting the same exam twice at the same time should leave one attempt for that student.

## What to check

| Scenario | Expected outcome |
| --- | --- |
| A student starts an exam for the first time | The service creates one attempt. |
| Two start requests arrive together | The student still has a single attempt. |
| A different student starts the same exam | Each student has an independent attempt. |

I used Jest to check the stored result after concurrent requests. I used k6 separately to see how the service behaved under load. The request timings and error rates answer a different question from the count of saved attempts.

## The permission check

I also tested teacher access to submissions. Two teachers can have the same role while teaching different subjects. The decision depends on which teacher is assigned to the subject attached to the submission.

## Technology stack

| Area | Technologies and techniques |
| --- | --- |
| Web client | React 19, TypeScript, React Router 7, Zustand, Axios |
| Interface | Tailwind CSS, PostCSS, Autoprefixer, Lucide React, React Toastify, Recharts, React Helmet Async |
| Learning materials | React-PDF, PDF.js, Multer, file-type, QRCode |
| API and data | Node.js, Express, REST, Mongoose, MongoDB, Docker Compose |
| Identity and sessions | JWT (jsonwebtoken), bcrypt, cookie-parser, HttpOnly cookies, role and ownership checks |
| Request controls | Helmet, CSP, CORS, express-rate-limit, express-validator, express-mongo-sanitize, DOMPurify, jsdom |
| Server utilities | compression, Morgan, dotenv, node-fetch, express-async-errors |
| Tests and performance | Jest, Supertest, React Testing Library, jest-dom, user-event, jsdom, k6, Web Vitals |
| Development | JavaScript, React Scripts, Nodemon, npm |

[Next note · Forsa →](./forsa.md)
