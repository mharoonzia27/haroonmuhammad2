# Customization Guide — Muhammad Haroon Portfolio

Almost every piece of personal data, media path, and contact configuration lives in **one file**:

```
src/data/siteConfig.ts
```

Follow the checklist below to replace all placeholders with your verified assets and details.

---

## 1. Replace Your Profile Photograph

1. Prepare a clear portrait photo (JPG, PNG, or WebP; square or 4:5 aspect ratio, ideally at least 800×800px).
2. Save it to:
   ```
   public/images/profile.jpg
   ```
3. Open `src/data/siteConfig.ts` and update:
   ```ts
   brand: {
     ...
     profileImage: '/images/profile.jpg',
     profileImageAlt: 'Portrait of Muhammad Haroon',
   }
   ```

---

## 2. Add Your Official Certificate Images & Details

1. Save your certificate scans/images inside `public/images/certificates/`:
   - `bs-computer-science.jpg`
   - `ibm-data-science.jpg`
   - `google-data-analytics.jpg`
   - `certified-nlp.jpg`
   - `basic-school-management.jpg`
2. In `src/data/siteConfig.ts`, update each entry in `credentials`:
   - `institution`: University / issuing platform
   - `date`: Actual completion month/year
   - `credentialId`: Official certificate ID (or remove/note)
   - `imagePath`: e.g. `'/images/certificates/ibm-data-science.jpg'`
   - `verifyUrl`: Optional public verification link

---

## 3. Update Employment Dates & Role Highlights

In `src/data/siteConfig.ts`, locate the `experience` array and replace:
- `dates`: e.g. `'2023 – Present'` or exact verified tenure
- `highlights`: verified responsibilities and contributions
- Remove `isCurrentNote` once updated

---

## 4. Attach Your CV / Resume PDF

1. Save your PDF resume as:
   ```
   public/cv/muhammad-haroon-cv.pdf
   ```
2. In `src/data/siteConfig.ts`, update:
   ```ts
   cv: {
     label: 'Download CV',
     filePath: '/cv/muhammad-haroon-cv.pdf',
     downloadName: 'Muhammad-Haroon-CV.pdf',
     isAvailable: true,
   }
   ```

---

## 5. Replace Sample Projects with Real Projects

1. Place project screenshots in `public/images/projects/`:
   - `project-1.jpg`
   - `project-2.jpg`
   - `project-3.jpg`
2. In `src/data/siteConfig.ts`, edit `projects[]`:
   - `title`: Real project title
   - `statusLabel`: e.g. `'Completed'` or `'In Progress'`
   - `description`: Problem, approach, and real outcome
   - `techStack`: Actual tools/libraries used
   - `imagePath`: e.g. `'/images/projects/project-1.jpg'`
   - `githubUrl`: Real GitHub repository URL
   - `liveUrl`: Real live demo URL (leave `''` if none)
   - `isPlaceholder`: Set to `false`

---

## 6. Configure Contact Email, Social Links & Contact Form

1. Open `src/data/siteConfig.ts`.
2. Update `socialLinks` with your real URLs for LinkedIn, GitHub, Facebook, and Email.
3. Update `contact.email` and `contact.locationLabel`.
4. To make the contact form send real emails without a custom backend:
   - Create a free account at [Formspree](https://formspree.io/).
   - Create a new form and copy the endpoint URL (format: `https://formspree.io/f/xxxxxxxx`).
   - Paste it into `contact.formEndpoint` in `src/data/siteConfig.ts`.
   - When `formEndpoint` is empty, the form stays in **Validation Preview Mode** so visitors see clear validation without broken network errors.

---

## 7. Run Locally & Build for Production

```bash
npm install
npm run dev      # Local development server at http://localhost:5173
npm run lint     # TypeScript type-check (tsc --noEmit)
npm run build    # Production build in dist/
npm run preview  # Preview the production build locally
```

## 8. Deploy

The built `dist/` folder deploys cleanly to **Vercel**, **Netlify**, **Cloudflare Pages**, or **GitHub Pages**.
- `public/404.html` is included as a static-host fallback.
- For SPA routing on Netlify, add a `_redirects` file with `/* /index.html 200`; on Vercel, add `vercel.json` with a catch-all rewrite to `/index.html`.
