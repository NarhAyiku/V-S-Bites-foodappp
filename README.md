<p align="center"><img src=".github/readme/badge.webp" alt="VS Bites logo" width="180"></p>

<h3 align="center">Campus food, a few taps away.</h3>

<table>
<tr>
<td align="center"><img src=".github/readme/jollof.webp" alt="Jollof rice" width="170"><br><b>Jollof</b></td>
<td align="center"><img src=".github/readme/kenkey.webp" alt="Kenkey with fried fish" width="170"><br><b>Kenkey</b></td>
<td align="center"><img src=".github/readme/fufu.webp" alt="Fufu in light soup" width="170"><br><b>Fufu</b></td>
<td align="center"><img src=".github/readme/burger.webp" alt="Burger" width="170"><br><b>Burger</b></td>
</tr>
</table>

<p align="center">Local favourites · Continental · Salads · Sides · Drinks</p>

## How ordering works

<img src=".github/readme/steps.webp" alt="Pick a dish, choose add-ons, pay cash or card, see your orders" width="100%">

Sign in with your phone number, add the extras you like, and see the total in cedis before you pay.

> **A prototype.** VS Bites is a working app for phones, but it isn't taking real orders yet.

<details>
<summary><b>Under the hood</b> (for developers)</summary>

<br>

### Started, not connected yet

The code also has screens for email sign-in, menu search, favourites, delivery
progress and an admin dashboard. Customers can't open them yet.

## Tech stack

| Part | Tools |
| --- | --- |
| App | Flutter, Dart 3.6 |
| State | `provider` |
| Payments | `flutter_stripe` |
| Firebase | `firebase_auth`, `cloud_firestore` |
| Saved on the phone | `shared_preferences` |
| Backend | A separate API, not in this repo |

## Project structure

```
lib/
├── main.dart          # start-up, Firebase and Stripe
├── const.dart         # backend address
├── Splash_Screen/     # splash and welcome screens
├── Navigation.dart/   # bottom navigation
├── components/        # shared widgets and phone sign-in
├── models/            # menu, cart and order data
├── orderpage/         # order history
├── pages/             # home, dish, cart, payment, settings, admin
├── services/auth/     # Firebase sign-in and Firestore
└── themes/            # light and dark themes
```

## Run it

You need Flutter with Dart 3.6, a Firebase project, a Stripe test account and a
backend that handles sign-in codes, orders and payments.

1. Get the code:

   ```bash
   git clone https://github.com/NarhAyiku/V-S-Bites-foodappp.git
   cd V-S-Bites-foodappp
   flutter pub get
   ```

2. Run `flutterfire configure` to create `lib/firebase_options.dart`.
3. Put your Stripe **publishable** key in `lib/main.dart`. Keep secret keys on the backend.
4. Set your backend's address in `lib/const.dart`.
5. Start the app with `flutter run`.

## Next

- [ ] Host the backend
- [ ] Connect search, favourites, delivery progress and the admin dashboard
- [ ] Notify customers when an order's status changes

## License

MIT

</details>
