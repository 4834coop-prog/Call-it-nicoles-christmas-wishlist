# Nicole’s Christmas Wishlist

A static wishlist site backed by Supabase.

- `index.html` is deployed on Vercel.
- Public gift catalogue reads from Supabase `public.gifts`.
- Admin editing uses Supabase passwordless email authentication and Row Level Security.
- Admin email: `4834coop@gmail.com`.
- Image uploads use the public `wishlist-images` bucket; upload, update and delete permissions are restricted by RLS.

The Supabase publishable key in the frontend is designed for public clients. Never place a Supabase service-role key in this repository or browser code.

## Deployment

The current production deployment was created directly through Vercel's deployment API. The GitHub repository is the source copy; automatic Git-triggered deployments still require the Vercel GitHub App integration to be installed and granted access to this repository.
