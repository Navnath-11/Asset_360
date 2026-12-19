# Solar Asset 360 V5 — Render evaluation build

## Deploy on Render
1. Create a GitHub repository and upload `index.html` and `render.yaml`.
2. In Render choose **New → Static Site**, connect the repository, and deploy.
3. Your app receives an `onrender.com` URL.

## Demo login
- Email: admin@solarasset.local
- Password: Solar360@123

## Included in this build
- Dashboard and project selection
- Project and asset/ICR create/edit
- QR generation and print
- QR lookup and camera scan where browser support exists
- SCB connectivity records
- Civil/electrical punch points
- Document attachment (1.5 MB demo limit)
- Basic user list and Admin/Engineer/Viewer role selection

## Important limitations — do not use as a live company system yet
This is a browser-local evaluation build. Login, users, project data, uploaded files and permissions are stored in that browser's localStorage. They do NOT synchronize between phones or users. The demo login is not secure authentication; role checks are UI-level only. Data can be lost if browser storage is cleared. QR codes resolve only on a browser that has the same local data.

To make it a genuine multi-user production system, the next stage needs a shared persistent backend and server-side authentication/authorization. Render static hosting alone cannot provide shared storage. No Supabase or SQL is required to test this package.
