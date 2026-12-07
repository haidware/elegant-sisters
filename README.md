# Membergram

Membergram is a multi-group community directory and photo-catalogue website for clubs, families, schools, alumni, and other groups. Visitors choose a group, view its landing page and member tree, open member catalogues in a swipeable popup, and scan personal QR codes. The sole administrator signs in with Railway-configured superuser credentials and can create groups and member profiles with a separate tree portrait, up to 10 catalogue photos, and one video.

## Set up the app

1. Install dependencies with `npm install`.
2. In the Supabase SQL Editor for your project, run the latest [`supabase/schema.sql`](./supabase/schema.sql). Re-run it after schema updates to add new database fields.
3. In Railway, configure `SUPER_USER_NAME` and `SUPER_USER_PASS_KEY` with the sole admin login credentials. Add `SUPABASE_SERVICE_ROLE_KEY` from the Supabase project's API settings. The server uses `SUPABASE_URL` if set, otherwise the existing `VITE_SUPABASE_URL`. These are server-only secrets: never prefix them with `VITE_` or expose them in client code. The service role key is required for authenticated admin operations and must remain private.
4. Copy `.env.example` to `.env.local` and set the Supabase anon key and server-only values for local development. The example already contains the project URL. The anon key is public; do not use the service role key in the browser.
5. To develop locally, start the API with `npm run dev:api` in one terminal and the website with `npm run dev` in another. The root URL (`/`) is the admin login. Use `/groups` to browse published groups; each group is available at `/<group-slug>`, with member catalogues at `/<group-slug>/<member-slug>`.

The database schema enables row-level security and grants browser clients read access only to published groups, members, and catalogue media. Admin writes go through the Railway server, which authenticates the Railway superuser credentials and uses the server-only Supabase service role key.

## Member media

The tree portrait is uploaded separately from the member's catalogue. Catalogue uploads support up to 10 images (50 MB each) and one video up to 3 minutes (50 MB). New members stay hidden until the selected media finishes uploading. Files are stored as their original bytes; images are not resized, cropped, filtered, or recompressed. The Supabase bucket limit is 50 MB per file and is configured in `supabase/schema.sql`; the Supabase project must allow that limit. The tree and catalogue use `object-fit: contain` so the full image remains visible. Selecting a member on the group tree opens their catalogue without leaving the page; the horizontal catalogue and expanded viewer support touch swipes, with keyboard and navigation controls for larger screens. Existing direct member URLs remain available for QR codes.

The public member tree and preview poster follow the reference tree's ranked tiers around the group's name. New Era Elegant Sisters International uses a full-width leafy tree with connected branches, portrait-fruit medallions, a central group badge, numbered camera placeholders, and readable green/gold name and role plaques. Its downloadable A4 poster instead arranges ranked portraits in a centered triangle, with the tree artwork removed and larger member images. Planned rank positions remain fixed as members are added. On smaller screens the portrait tree grows vertically so member labels remain legible. A member's separate portrait upload is used for this tree layout.

The selected group's tree export makes a shareable PNG or a single-page A4 PDF without QR codes. The Elegant Sisters tree exports at A4 portrait proportions and fills the full page in its PDF, making the PNG suitable for full-page placement in a Word document; its larger member portraits are arranged in a triangle without the tree artwork. Other groups use landscape orientation. The export keeps member portraits, names, and titles together in a print-friendly layout. Group slugs `admin`, `assets`, and `groups` are reserved.

## Group size and tree ranks

When creating a group, enter its planned number of members. For existing groups, update the planned size in the admin form. Assign each member a unique tree rank from 1 through that total; the next unused rank is suggested automatically. Ranks determine the member order and number shown in the public tree, preview poster, and downloadable image/PDF. Empty planned positions show a numbered portrait placeholder and are replaced when a member is added at that rank. The admin member list shows progress against the planned group size. To set New Era Elegant Sisters International to the supplied 35-position tree, run [`supabase/set-elegant-sisters-member-count.sql`](./supabase/set-elegant-sisters-member-count.sql) in the Supabase SQL Editor.

## Group links and QR codes

Each group's public page is available at `/<group-slug>`. The admin dashboard lists each group's full URL and generates a downloadable QR code for that URL; scanning it opens the group's tree and member catalogues. Links and QR codes use the current site origin, so production codes should be downloaded from the deployed site.

## Commands

- `npm run dev` — local development server
- `npm run build` — TypeScript check and production build
- `npm run lint` — Oxlint
- `npm run preview` — preview the production build
- `npm start` — serve the production build on `PORT` (Railway)
