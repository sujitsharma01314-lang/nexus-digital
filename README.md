# NEXUS DIGITAL — deployment project

This is the Vite + React version of the supplied NEXUS source. The original visual design and major sections are retained.

## Included

- Responsive React frontend with the original red / black / white styling.
- Four service cards, portfolio concepts, process section and project estimator.
- Contact and quotation forms configured for Netlify Forms.
- WhatsApp contact links.
- NEXUS AI routed through a Netlify Function so the Gemini API key stays server-side.
- Optional Firebase Authentication and Firestore support for the private admin/project dashboard.
- Admin UI is allow-listed by `VITE_ADMIN_EMAIL`; Firestore rules must also be deployed for actual data protection.

## Run locally

1. Install Node.js 20 or newer.
2. Extract this folder.
3. In this folder run:

   ```bash
   npm install
   npm run dev
   ```

4. Open the local address printed by Vite.

The public frontend and estimator can be previewed without Firebase. Netlify Forms submissions are captured only after deployment to Netlify; local form posts will not be stored by Netlify.

## Publish on Netlify

1. Create a GitHub repository and upload the contents of this folder (not the outer ZIP folder).
2. In Netlify choose **Add new site → Import an existing project** and connect the repository.
3. Netlify reads `netlify.toml`; build command is `npm run build` and publish directory is `dist`.
4. After the first deployment, open **Forms** in Netlify and confirm `contact-enquiry` and `quote-request` appear. Submit a test enquiry from the live site.
5. In **Site configuration → Environment variables**, add `GEMINI_API_KEY` if you want the AI assistant enabled. Redeploy after adding it. Never put this key in frontend code or a `VITE_` variable.

## Optional Firebase admin dashboard

The public site and Netlify enquiry forms do not require Firebase. To enable the private project-management dashboard:

1. Create a Firebase project and enable **Authentication → Email/Password**.
2. Create the administrator account yourself in Firebase Authentication. Do not enable public sign-up in the website.
3. Create a Firestore database.
4. Copy the Firebase web-app configuration into the Netlify environment variables listed in `.env.example` (the six `VITE_FIREBASE_*` values), and set `VITE_ADMIN_EMAIL` to the exact admin email.
5. In Firebase Authentication, copy the administrator's **UID**. Replace `ADMIN_UID_HERE` in `firestore.rules` with that UID, then publish the rules to Firestore.
6. Redeploy the Netlify site.

The Firestore rules are deliberately admin-only. The frontend email check alone is not security; the UID rule is essential. Do not loosen the rules to public read/write.

## Important limitations

- The sample portfolio entries are labelled concept demonstrations in the original source; do not present them as completed client projects unless they are real.
- The project tracker shows sample projects until Firebase is configured and real projects are entered.
- Netlify Forms stores leads in the Netlify dashboard. The Firebase admin screen is for Firestore records and will not automatically import Netlify form submissions.
- AI usage may incur charges or be subject to the Gemini account's usage limits. Add billing/limits as appropriate before promoting it publicly.
- Verify the phone numbers, email address, service descriptions, pricing, and business permissions before launch.
