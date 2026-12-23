[← Shazly Youssef](https://github.com/ShazlyYousef) · Forsa

# Who gets notifications when a phone changes hands?

A student signs out of Forsa and lends the phone to a classmate. The app shows the login screen, but that screen tells us nothing about where the next notification will go.

I worked on authentication and profile privacy in the Flutter app. For notifications, I connected the Firebase messaging token to the signed-in account through Supabase.

## The account switch

| Event | Registration behavior |
| --- | --- |
| A student signs in | Register the device token for that account. |
| The student signs out | Remove the association with that account. |
| A classmate signs in | Register the current token for the classmate. |

## A regression check I would keep

Use two test accounts on the same device. After switching accounts, check the registration records and send a harmless test notification to each account separately. The phone should receive only the second student’s notification.

This separates two checks that are easy to confuse. Signing out ends an app session. Removing the old notification registration changes where future messages are sent.

## Technology stack

| Area | Technologies and techniques |
| --- | --- |
| Mobile client | Flutter, Dart, Riverpod, StateNotifier |
| Identity and data | Supabase Flutter SDK, Supabase Auth, JWT sessions, PostgreSQL, Supabase Storage |
| Database access | Row-level security (RLS), SQL views for public profile data, database functions via Supabase RPC |
| Device state | SharedPreferences for onboarding, flutter_dotenv for environment configuration |
| Notifications | Firebase Cloud Messaging (FCM), device token registration and removal |
| Quality assurance | Dart static analysis, Flutter unit tests, Mocktail |

[Back to the profile →](https://github.com/ShazlyYousef)
