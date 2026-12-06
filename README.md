# V's Bites: Food Ordering App

A Flutter app for ordering food on campus. Pick a dish, choose your add-ons, and
pay with cash or card.

Built by [Benjamin Narh](https://github.com/NarhAyiku).

## Features

- **Phone sign-in** with a one-time code
- **Menu** in five categories: Local, Continental, Salads, Sides and Drinks, priced in cedis
- **Add-ons** for each dish
- **Cart** with quantities and a running total
- **Cash or card** at checkout. Card payments use Stripe in test mode
- **Order history**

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

## Author

**Benjamin Narh**, AI and software engineer in Accra, Ghana

- Portfolio: [benjamin-dev-pink.vercel.app](https://benjamin-dev-pink.vercel.app)
- GitHub: [@NarhAyiku](https://github.com/NarhAyiku)
- LinkedIn: [benjamin-narh-064420356](https://www.linkedin.com/in/benjamin-narh-064420356)

## License

MIT
