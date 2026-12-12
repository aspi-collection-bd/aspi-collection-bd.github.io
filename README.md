# ASPI Collection — GitHub Pages + Supabase store

This project uses:
- GitHub Pages for the public website
- Supabase Database for products
- Supabase Storage for product photos
- Supabase Auth for admin sign-in

The public catalogue can be viewed by everyone. Only the user UUIDs listed in `admin_users` can upload, edit, or delete products.

## 1. Create the Supabase backend
1. Create a project at https://supabase.com/.
2. Open **SQL Editor** and run all SQL from `supabase-setup.sql`.
3. Open **Project Settings → API** (or **Data API**) and copy:
   - Project URL
   - anon / publishable public key
4. Open `index.html` and replace:
   - `YOUR_SUPABASE_PROJECT_URL`
   - `YOUR_SUPABASE_ANON_PUBLIC_KEY`
   with the values from your project.
   The anon/publishable key is intended for browser use. NEVER put a `service_role` or secret key in this website.

## 2. Create your admin login
1. In Supabase, open **Authentication → Users**.
2. Add a user with your own email and a strong password.
3. Copy that user's UUID.
4. In SQL Editor, run:
   `insert into public.admin_users (user_id) values ('YOUR-USER-UUID');`
5. Keep public sign-ups disabled. Only add admin users yourself.

## 3. Connect the Facebook Messenger order button
The Facebook share link you supplied is kept as a fallback link. A share URL does not reveal a reliable Messenger page username.
For a direct Messenger link, find your Page username and replace `PAGE_MESSENGER_URL` in `index.html` with:
`https://m.me/YOUR_PAGE_USERNAME`
The customer will still need to press Send in Messenger; this static website cannot send a message silently on their behalf.

## 4. Add products
1. Open your deployed website.
2. Press **ADMIN** or **Manage products**.
3. Sign in with the admin email/password created above.
4. Enter product name, price, fabric, sizes and description.
5. Select one or more product photos and press **SAVE PRODUCT**.
6. The product and photos are stored online and become visible to all visitors.

The supplied pastel-blue floral outfit images appear as a starter/demo listing. The price is intentionally unset because no price was visible in the supplied screenshots. You can edit it or delete it from the dashboard.

## 5. Publish with GitHub Pages
1. Create a GitHub repository, e.g. `aspi-collection-store`.
2. Upload `index.html`, `supabase-setup.sql`, `README.md`, and the `assets` folder.
3. Open repository **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select branch `main` and folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish the website.

## Notes
- This is a client-side storefront with a hosted database/storage backend.
- Supabase policies restrict product writes and photo uploads to admin UUIDs.
- The website does not collect payments or automatically dispatch orders.
- Before publishing, test admin login, adding a product, customer viewing, and Messenger handoff.
