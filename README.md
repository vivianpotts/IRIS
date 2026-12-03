<img width="362" height="291" alt="iris logo" src="https://github.com/user-attachments/assets/67238730-8f32-4c40-9860-997fd7ac4eaa" />

IRIS is an interactive platform using eye tracking to let people choose from a board of options.

## Sign-in and saved data

The app can be used as a guest without an account. Google sign-in and cloud saves use Supabase Auth and Postgres. To enable them:

1. Create a Supabase project and enable Google as an Auth provider. Add the deployed site URL (and your local development URL, such as `http://localhost:8000`) to the Supabase project's allowed redirect URLs.
2. In `index.html`, replace `YOUR_SUPABASE_URL` and `YOUR_SUPABASE_PUBLISHABLE_KEY` with the project's URL and publishable/anon key. These are client-side values; never put a `service_role` key in this file.
3. Run this SQL in the Supabase SQL Editor:

   ```sql
   create table if not exists public.iris_profiles (
     user_id uuid primary key references auth.users (id) on delete cascade,
     calibration jsonb,
     input_sets jsonb not null default '[]'::jsonb,
     updated_at timestamptz not null default now()
   );

   alter table public.iris_profiles enable row level security;

   create policy "Users can read their own IRIS profile"
     on public.iris_profiles for select
     to authenticated
     using ((select auth.uid()) = user_id);

   create policy "Users can create their own IRIS profile"
     on public.iris_profiles for insert
     to authenticated
     with check ((select auth.uid()) = user_id);

   create policy "Users can update their own IRIS profile"
     on public.iris_profiles for update
     to authenticated
     using ((select auth.uid()) = user_id)
     with check ((select auth.uid()) = user_id);
   ```

Signed-in users can save their eight-option input sets and a WebGazer calibration profile. The calibration profile contains eye-feature samples and screen positions used by the gaze model, not webcam video. It is stored with the user's account and protected by row-level security. Guest data remains in the current browser session and is not uploaded.
