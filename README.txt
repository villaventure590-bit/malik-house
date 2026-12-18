ABDUL MALIK APARTMENTS — WEBSITE PACKAGE

1. Extract this ZIP.
2. Open the extracted folder in VS Code.
3. Open index.html with Live Server.
4. Sign in using your Supabase Auth owner account. The user must also have a row in public.admin_users.
5. The Supabase project URL and publishable key are already configured in js/script.js.

FLAT IMAGES
Four original local SVG apartment-room illustrations are included in assets/flats.
The dashboard rotates these four illustrations across the flat cards. Every flat card displays an image.
Replace the SVG files with your own properly licensed apartment photos if desired.

DATABASE
This package expects the existing tables:
admin_users, flats, tenants, rental_agreements, rent_invoices, payments.
The code uses the existing columns from the SQL setup discussed earlier.
To create 50 apartments, run this SQL in Supabase SQL Editor:

INSERT INTO public.flats (flat_number, status, monthly_rent)
SELECT n, 'vacant', 0
FROM generate_series(1, 50) AS n
ON CONFLICT (flat_number) DO NOTHING;

IMPORTANT LIMITATIONS
- The current tenants table has one address column. The form includes permanent address, but only current address is saved until you add a permanent_address column and update the code.
- End Tenancy archives the agreement and preserves the tenant, invoice and payment history.
- The app does not yet send automatic WhatsApp reminders or generate monthly invoices.
- Do not expose a Supabase service-role key in browser code.
- Keep Row Level Security enabled and restrict tenant personal data to authorized owner accounts.
- Test with dummy tenant information before using real records.
