# 🍽️ Foodie - Flutter Food Discovery App

A beautiful, full-featured Flutter food app powered by **TheMealDB API**.

---

## 📱 Features

### 1. State Management (Light & Dark Mode)
- **Provider** package for global state management
- Smooth animated light/dark mode toggle
- Persists user preference via `shared_preferences`

### 2. Main Screen (Bottom Navigation Bar)
- Custom animated bottom navigation bar
- Badge counter on Favorites tab
- `IndexedStack` for instant tab switching without rebuilds

### 3. Home Screen
- **Hero "Today's Pick"** — random meal with refresh button
- **Trending Now** — horizontal scroll of featured meals
- **Browse by Category** — animated category chip filter
- **Category Meals** — list view of meals in selected category
- Shimmer loading states throughout

### 4. Detail Screen
- Full-screen hero image with parallax scroll
- Ingredient list with quantity breakdown
- Step-by-step numbered instructions
- YouTube video launcher
- Favorite toggle from detail view
- Animated title fade-in on scroll

### 5. Search Screen
- Real-time search via TheMealDB API
- Popular searches quick-tap chips
- Result count with query highlight
- Favorite toggle directly from search results

### 6. About Us Screen
- Animated gradient header
- App info cards (mission, features)
- Team member section
- Live light/dark mode switch toggle
- API attribution to TheMealDB
- Contact & support links

---

## 🔌 API Used

**[TheMealDB](https://www.themealdb.com/api.php)** — Free, open-source meal database

| Endpoint | Purpose |
|---|---|
| `/random.php` | Random meal of the day |
| `/categories.php` | All food categories |
| `/filter.php?c={category}` | Meals by category |
| `/search.php?s={name}` | Search meals by name |
| `/lookup.php?i={id}` | Full meal detail by ID |
| `/search.php?f={letter}` | Meals by first letter |

**Base URL:** `https://www.themealdb.com/api/json/v1/1`

---

## 🛠️ Tech Stack

| Package | Version | Use |
|---|---|---|
| `provider` | ^6.1.1 | State management |
| `http` | ^1.2.0 | API requests |
| `cached_network_image` | ^3.3.1 | Image caching |
| `shared_preferences` | ^2.2.2 | Theme persistence |
| `shimmer` | ^3.0.0 | Loading skeletons |
| `url_launcher` | ^6.2.4 | YouTube links |

---

## 🚀 Getting Started

### Prerequisites
- Flutter SDK >= 3.0.0
- Dart SDK >= 3.0.0

### Installation

```bash
# Clone the repo
git clone https://github.com/yourname/food_app.git
cd food_app

# Install dependencies
flutter pub get

# Run the app
flutter run
```

### Build

```bash
# Android
flutter build apk --release

# iOS
flutter build ios --release

# Web
flutter build web
```

---

## 📁 Project Structure

```
lib/
├── main.dart                    # App entry point
├── models/
│   └── meal.dart                # Meal, MealPreview, Category models
├── providers/
│   ├── theme_provider.dart      # Light/dark theme state
│   └── meal_provider.dart       # Meal data state
├── services/
│   └── meal_service.dart        # TheMealDB API calls
├── screens/
│   ├── main_screen.dart         # Bottom nav container
│   ├── home_screen.dart         # Home with featured meals
│   ├── detail_screen.dart       # Full meal details
│   ├── search_screen.dart       # Search interface
│   ├── favorites_screen.dart    # Saved meals
│   └── about_screen.dart        # App info
├── widgets/
│   ├── meal_card.dart           # Reusable meal cards
│   └── shimmer_widgets.dart     # Loading skeletons
└── utils/
    └── constants.dart           # Colors, constants, category emojis
```

---

## 🎨 Design

- **Primary Color:** `#FF6B35` (Vibrant Orange)
- **Font:** System font with bold weights
- **Dark Mode:** Deep navy background (`#0D0D1A`) with card surfaces (`#1E1E2E`)
- **Light Mode:** Warm cream background (`#F8F4F0`) with white cards
- **Animations:** Hero transitions, shimmer loading, animated containers

---

## 📸 Screens Preview

| Home | Detail | Search | About |
|---|---|---|---|
| Featured meals + categories | Ingredients & instructions | Real-time search | App info & settings |

---

## 📄 License

MIT License — free to use and modify.
