# V-S-Bites — Food Ordering App

A modern cross-platform food ordering app for the V-S-Bites kitchen, built with
Flutter, Firebase, and Stripe. Browse a curated menu of local and continental
dishes, build a cart, pay online, and track delivery progress — all from a single
codebase that targets iOS, Android, Web, and desktop.

> Built by [Benjamin Narh](https://github.com/NarhAyiku) as a fullstack mobile
> project — from Firebase-backed auth through Stripe checkout and live order
> status.

---

## ✨ Features

- **Authentication** — email/password sign-up and login via Firebase Auth.
- **Menu browsing** — five curated categories (Local, Continental, Drinks, Salads, Sides) with per-item images, descriptions, and prices.
- **Search** — fast in-memory search across the full menu.
- **Cart** — add / remove / adjust quantity, live total, persisted across sessions.
- **Stripe checkout** — card payments via `flutter_stripe` + `flutter_credit_card`, with a secure backend hand-off.
- **Delivery tracking** — animated order progress page from *Received* → *Preparing* → *Out for delivery* → *Delivered*.
- **Admin panel** — internal screens for managing orders and menu items.
- **Favorites** — save go-to dishes with a like button.
- **Cloud Firestore** — orders, users, and menu state live in Firestore so every device stays in sync.
- **Cross-platform** — single Flutter codebase ships to Android, iOS, Web, macOS, Windows, and Linux.

---

## 🧰 Tech stack

| Layer          | Tools                                                    |
| -------------- | -------------------------------------------------------- |
| **Language**   | Dart 3.6                                                 |
| **Framework**  | Flutter                                                  |
| **State**      | `provider`                                               |
| **Auth**       | `firebase_auth`                                          |
| **Database**   | `cloud_firestore`                                        |
| **Payments**   | `flutter_stripe`, `flutter_credit_card`                  |
| **Networking** | `http`, `url_launcher`                                   |
| **Storage**    | `shared_preferences`                                     |
| **UI polish**  | `flutter_svg`, `like_button`, `gap`, `cupertino_icons`   |
| **Platforms**  | Android · iOS · Web · macOS · Windows · Linux            |

---

## 📂 Project structure

```
lib/
├── main.dart              # app entrypoint + Firebase init
├── const.dart             # app-wide constants
├── Navigation.dart/       # main bottom-nav shell
├── Splash_Screen/         # branded splash animation
├── components/            # shared widgets (buttons, cards, inputs)
├── models/                # data models (Food, CartItem, Order, User)
├── pages/
│   ├── home_page.dart
│   ├── login_page.dart
│   ├── register_page.dart
│   ├── CategoryPage.dart
│   ├── ContinentalSection.dart
│   ├── FoodSearchBar.dart
│   ├── food_page.dart
│   ├── cart_page.dart
│   ├── payment_page.dart
│   ├── StripeService.dart
│   ├── sendPaymentToBackend.dart
│   ├── delivery_progress.dart
│   ├── Successfulpage.dart
│   ├── settings_page.dart
│   └── admin/             # admin-only screens
├── orderpage/             # order detail / history
├── services/              # Firebase + API service layer
└── themes/                # light / dark themes
assets/images/
├── Local/                 # jollof, banku, fufu, waakye, etc.
├── Continental/           # pizza, burgers, pasta
├── Drinks/                # smoothies, sodas, juices
├── Salads/                # garden, caesar, fruit salads
└── Sides/                 # sides and add-ons
```

---

## 🚀 Getting started

### Prerequisites

- Flutter 3.x (Dart SDK 3.6+) — [install guide](https://docs.flutter.dev/get-started/install)
- A Firebase project with Auth + Firestore enabled
- A Stripe account (test keys are fine for development)
- Android Studio / Xcode for mobile builds

### 1. Clone and install

```bash
git clone https://github.com/NarhAyiku/V-S-Bites-foodappp.git
cd V-S-Bites-foodappp
flutter pub get
```

### 2. Wire up Firebase

```bash
# Install FlutterFire CLI once
dart pub global activate flutterfire_cli

# Generate firebase_options.dart for your project
flutterfire configure
```

Enable **Email/Password** in Firebase Authentication and create a Firestore
database in production mode.

### 3. Configure Stripe

Add your Stripe publishable key in `lib/pages/StripeService.dart` (or move it
to an environment variable — recommended for anything committed to git).

### 4. Run

```bash
flutter run            # pick a device from the prompt
flutter run -d chrome  # web
flutter run -d macos   # desktop
```

### 5. Build for release

```bash
flutter build apk --release      # Android
flutter build ios --release      # iOS
flutter build web --release      # Web (outputs to build/web)
```

---

## 📱 Screens

The app flow maps to the pages under `lib/pages/`:

1. **Splash** → branded intro while Firebase initializes
2. **Login / Register** → Firebase Auth
3. **Home** → featured items and category shortcuts
4. **Category / Search** → browse or find dishes
5. **Food detail** → photo, description, price, add-to-cart
6. **Cart** → review items, edit quantities, see live total
7. **Payment** → Stripe card form with `flutter_credit_card`
8. **Delivery progress** → live status timeline
9. **Settings** → profile, favorites, sign out
10. **Admin** → internal order and menu management

---

## 🛣️ Roadmap

- [ ] Switch Stripe key management to `--dart-define` env vars
- [ ] Push notifications for order status changes
- [ ] Google / Apple social sign-in
- [ ] Guest checkout
- [ ] Multilingual support (English + Twi)
- [ ] Public web deployment

---

## 👤 Author

**Benjamin Narh** — AI & Software Engineer, Accra, Ghana

- GitHub: [@NarhAyiku](https://github.com/NarhAyiku)
- LinkedIn: [benjamin-narh-064420356](https://www.linkedin.com/in/benjamin-narh-064420356)
- Portfolio: *(coming soon)*

---

## 📝 License

MIT — feel free to use the code for learning and your own projects.
