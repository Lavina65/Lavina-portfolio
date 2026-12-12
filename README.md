# Lavina Peter — Portfolio (2027 edition)

## Run locally
Install Node.js LTS. Open this folder in VS Code and run:

```powershell
npm.cmd install
npm.cmd run dev
```

Open the local address shown by Vite. To create a production bundle run `npm.cmd run build`.

## Customize
- Your portrait is `public/profile.jpg` (currently the grey-top selfie). Replace it with any JPG using the same filename.
- `public/about.jpg` is the cafe photograph; `public/internship.jpg` is the Rajasthan Police photo.
- All five certificate previews are in `public/certificates/`, including the Scaler DBMS certificate.
- Your public profile links are in `src/main.jsx` in the `PROFILE` object.
- To activate email contact, add your address to `PROFILE.email`.
- To activate the resume button, place your PDF at `public/resume.pdf`.
- Projects are listed in `src/main.jsx`; no repository links are invented.
- The AI-Powered Access Control System is explicitly marked in development, based on the supplied 0th-review presentation.

## Deploy
Push the folder to GitHub, then import the repository into Vercel. Framework preset: Vite; build command: `npm run build`; output directory: `dist`.

## Latest changes
- Removed Portfolio / 2027 heading and pink scrolling ribbon.
- Replaced project thumbnails with editorial, expandable project rows.
- Updated hero copy and removed Based in India.
- Added email and downloadable resume PDF.


## Deployment to Vercel
1. Push the contents of this `lavina-portfolio` folder (the one containing `package.json`) to a GitHub repository.
2. Import that repository at https://vercel.com/new.
3. Choose Vite if prompted. Build command: `npm run build`; output directory: `dist`.
4. Click Deploy. Future GitHub pushes redeploy the site.

Your public contact email and social links are in `src/main.jsx`. The first hero photograph is `public/profile.jpg`.
