# Three-phone live demonstration

This guide describes a real shared-backend demonstration. Do not use `?demo=1`: that mode uses browser-local storage and cannot synchronize independent phones.

## What the current code actually supports

- Each phone signs into a separate Supabase Auth account and loads its profile from the shared Supabase project.
- SOS records, acknowledgements, location updates, messages and notifications are stored in Supabase.
- Supabase Realtime listens for database changes. A device must be online, signed in and have the app open for the in-app alarm/chat refresh to appear immediately.
- SOS visibility is currently community/role-based: the sender, approved members on the same street, emergency volunteers and administrators can see the SOS. The current app does not have a separate family-circle invitation/connection system.
- The current OTP provider is a browser-generated demo code. It is not delivered by SMS and does not prove control of the phone number.
- Voice calling is disabled unless the build is explicitly configured with `VITE_ENABLE_VOICE_CALLING=true`. It is not needed for SOS or messaging.
- Background push delivery is not implemented by the current in-app Realtime listener. Keep the app open on responder devices for this demonstration. Do not claim a background notification was delivered.

## One-time hosted setup

1. Use the hosted Supabase project configured by the GitHub Pages Actions variables `VITE_SUPABASE_URL` and `VITE_SUPABASE_ANON_KEY`. The anon key is public; never add a service-role key to the browser build.
2. In Supabase SQL Editor, apply `supabase/migrations/20261223090000_phone_auth_first_admin.sql` if it has not already been applied. It installs the `public.register_member(...)` RPC needed by hosted registration. The repository's `docs/STATUS.md` records that hosted registration was previously blocked by this missing function.
3. Confirm `supabase/setup.sql` has been applied to the same project. It creates the SOS, messages, notifications tables, RLS policies and adds those tables to `supabase_realtime`.
4. In GitHub Actions variables, confirm the Supabase URL and anon key are set. The workflow builds with `VITE_ENABLE_VOICE_CALLING=false`; calling stays off.
5. Push/merge the tested branch to `main` only after review, then wait for the GitHub Pages deployment workflow to finish successfully.
6. Open the deployed HTTPS app without `?demo=1`. On each device open Settings → Pre-demo self-check (or `/#/check`) and inspect the cloud and live-update results.

## Three-phone run of show

Use fictional names and test numbers. Do not enter real emergency contact details or trigger a real emergency.

| Device | Account | Role and setup |
| --- | --- | --- |
| Phone 1 | Resident A | Register first if you want this account to become the initial community admin; otherwise use the designated first organizer account. |
| Phone 2 | Volunteer B | Register as **Emergency volunteer**. |
| Phone 3 | Resident C | Register as **Resident** on the same street as Phone 1. |

1. Connect all phones to the internet. Open the same deployed HTTPS URL on all three devices, without `?demo=1`.
2. Register separate accounts using unique test phone numbers and the displayed demo OTP. Complete each profile. Registration requires the hosted migration above.
3. On all three devices, keep the app open and signed in. Open the member directory to confirm that the accounts are visible.
4. On Phone 1, open Safety → SOS. Keep location sharing enabled and grant location permission. Tap SOS twice to confirm the fictional test event.
5. On Phone 2 and Phone 3, wait for the in-app SOS alarm. The volunteer and same-street resident should be eligible to see the request under the current RLS/role rules. Open the request and confirm its details.
6. On Phone 2, open the live map and tap **Acknowledge**. Confirm the status update appears on Phone 1 and other subscribed devices.
7. On Phone 2, open Directory, select Phone 1's profile and start a private chat. Send a test message. On Phone 1, confirm the message appears; reply and confirm it appears on Phone 2.
8. Repeat a message between Phone 1 and Phone 3 if you want to demonstrate a second independent conversation.
9. Resolve/cancel the test SOS from the sender device and verify the status update on responders' devices.

## Troubleshooting

- **Registration fails with a missing function / 404:** apply the phone registration migration in Supabase SQL Editor, then retry.
- **Device shows local/demo mode:** remove `?demo=1`; verify the Pages build received the Supabase URL and anon key.
- **SOS not visible:** verify all accounts are approved, the volunteer has the Emergency volunteer role or residents share the same street, and `supabase/setup.sql` policies are applied.
- **No live refresh:** confirm each device is online, signed in, app is open, and Supabase Realtime is enabled for the relevant tables in the `supabase_realtime` publication.
- **Location missing:** use HTTPS, grant location permission and keep the sender's SOS screen open. The sender browser controls GPS availability.
- **Message not delivered:** check the app's connection/error state and Supabase RLS. A message is private to its sender and recipient; this is one-to-one messaging, not a public room.
- **No alert while app is closed:** expected with the current implementation; background push notifications need a separate push-delivery integration and are not part of this demo.
- **OTP appears in a banner:** expected for the demo provider. It is not a real SMS authentication service.

## Safety and demo limitations

The app does not automatically contact police or an ambulance. The 112 control opens the device dialer. Use only fictional test events. This is a project demonstration, not a production emergency-response service.
