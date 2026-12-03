# KnitHacker v1.1 — No-login preview

## Included
- Direct dashboard access after connecting Supabase (no login screen)
- First-open Supabase connection form
- Consumption calculator: Men's, Boys', and width adjustment
- Style-code-based supply-chain tracking
- Automatic pending-day count and >7-day overdue label
- Follow-up history
- Supplier/person and style summaries
- CSV export
- Responsive black-and-white interface

## Deploy
1. Cloudflare Pages should be connected to this GitHub repository and deploy the `main` branch.
2. The updated `index.html` will deploy automatically after this commit.
3. Open the Cloudflare Pages URL. On first visit, enter the Supabase Project URL and the publishable key (or legacy anon key).
4. Save the connection. The app opens directly to the dashboard; the connection is saved in that browser.

## Required Supabase access policy for no-login mode

**Warning:** No-login mode is public. Anyone who can access the website can potentially read, create, change, or delete the records. Do not use it for confidential or business-critical information until proper authentication and role permissions are restored.

The earlier KnitHacker SQL setup was designed for authenticated users. To permit this no-login preview, run the following in Supabase SQL Editor only if you accept public read/write access:

```sql
grant select, insert, update, delete on table
  public.styles,
  public.consumption_records,
  public.supply_chain_records,
  public.supply_chain_followups
to anon;

grant usage, select on all sequences in schema public to anon;

create policy "knithacker_anon_all_styles"
on public.styles for all to anon
using (true) with check (true);

create policy "knithacker_anon_all_consumption"
on public.consumption_records for all to anon
using (true) with check (true);

create policy "knithacker_anon_all_supply_chain"
on public.supply_chain_records for all to anon
using (true) with check (true);

create policy "knithacker_anon_all_followups"
on public.supply_chain_followups for all to anon
using (true) with check (true);
```

If a policy with one of these names already exists, drop that policy first or choose a different policy name. Keep Row Level Security enabled. Never put a Supabase service_role/secret key in this website.

## Later: restore authentication
When ready, re-enable Supabase authentication and replace public anon policies with role-based policies for Admin, Editor, and Viewer. Remove the four `knithacker_anon_all_*` policies and revoke anon table privileges.

## Calculation
Width adjustment = existing/CAD consumption × old width ÷ new width.
Men's and Boys' values are saved as entered. Confirm the units and consumption method used by your team before operational use.
