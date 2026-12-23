[← Shazly Youssef](https://github.com/ShazlyYousef) · Medad Nursing Platform

# What stays on a shared computer after logout?

Imagine a nursing student finishing an exam in a computer lab. The next student sits down and presses Back. What could still be visible?

I used Burp Suite to review the student and admin flows, including response headers and cookie attributes. I looked at three places where data can outlive the screen that displayed it.

| Where | What I worked on |
| --- | --- |
| HTTP cache | I set `Cache-Control: no-store` on sensitive responses. |
| Browser storage | I added `Clear-Site-Data` to the logout response to request cleanup in supporting browsers. |
| Application memory | I reviewed Zustand state resets, pending requests and timers so that old work would not repopulate a new session. |

## What I would check after a change

On a test device, sign out of a student account, go back, refresh and then sign in with a different test account. Check the visible page and the data returned to the second account. Separately verify that the server rejects the old session. Clearing browser data alone cannot establish that.

<details>
<summary>Routing, deployment and performance</summary>

I kept internal routes out of the public sitemap and crawler instructions, validated route identifiers and returned HTTP 404 for missing pages. I also added structured data compatible with the site’s Content Security Policy.

I used lazy loading, configured the Vite and Nginx deployment to pick up the site domain at runtime, and worked on how rate limiting handles Redis interruptions.

</details>

## Technology stack

| Area | Technologies and techniques |
| --- | --- |
| Web client | JavaScript, Vite, Zustand, lazy loading, AbortController, timer cleanup |
| Session security | Burp Suite, HTTP cookies, Set-Cookie, Cache-Control, Clear-Site-Data |
| Content and indexing | Content Security Policy (CSP), structured data, X-Robots-Tag, robots.txt, sitemap.xml |
| Delivery and routing | Nginx, Docker, runtime site URL configuration, UUID validation, HTTP 404 responses |
| Performance and reliability | Core Web Vitals, browser memory and network profiling, Redis rate limiting |
| Development workflow | Antigravity IDE, Claude Sonnet for repository analysis, Gemini Flash for implementation tasks |

[Next note · Elno5ba →](./elno5ba.md)
