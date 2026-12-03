# KnitHacker v1.0

## Included
- Responsive black-and-white dashboard
- Supabase email/password sign-in
- Consumption calculator (Men's, Boys', width adjustment)
- Style-code-based supply-chain tracking
- Automatic pending-day count and >7-day overdue label
- Follow-up history
- Supplier/person and style summaries
- CSV export
- Admin / Editor / Viewer UI permissions

## Setup
1. Deploy `index.html` to Cloudflare Pages (or test locally using a local web server).
2. In the app, open Settings and enter:
   - Supabase Project URL
   - Supabase publishable key (or legacy anon key)
3. Save and test the connection.
4. Create users in Supabase Dashboard > Authentication > Users.
5. The first admin role must be assigned by a trusted project owner in Supabase SQL Editor. Example:
   UPDATE public.profiles SET role = 'admin' WHERE id = 'USER_UUID';
   Get USER_UUID from Authentication > Users.
6. Admin can promote other users by updating their profile role in the SQL Editor.

## Security notes
- Never place the Supabase `service_role` / secret key in this browser app.
- This app expects the public tables and RLS policies created by the KnitHacker database setup SQL.
- The browser app uses only the public publishable/anon key; row-level security must remain enabled.
- The initial SQL policies permit authenticated editors/admins to write. Verify policies before using with business-critical data.

## Important calculation note
Width adjustment is calculated as:
Adjusted consumption = existing/CAD consumption × old width ÷ new width.
Men's and Boys' values are saved as entered. Confirm the unit and consumption method used by your team before operational use.
