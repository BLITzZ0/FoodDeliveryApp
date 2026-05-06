# Food Order Application

A Flutter mobile-only food ordering app built with Firebase backend and Riverpod state management. This project includes role-based access control for customers and restaurant owners, Firestore security rules, responsive UI, offline readiness, and push notifications integration.

## Features

- Firebase Authentication
  - Email/password login
  - Phone OTP login
  - Optional Google Sign-In
- Role Based Access Control (RBAC)
  - `customer`
  - `owner`
- Customer features
  - Browse restaurants
  - View menu items
  - Add to cart
  - Place COD order
  - Track orders
  - Profile management
- Owner features
  - Menu management
  - Incoming order list
  - Order status updates
  - Revenue summary
- Firebase services
  - Cloud Firestore
  - Firebase Storage
  - Firebase Cloud Messaging
- Clean architecture
  - `services/`
  - `repositories/`
  - `providers/`
  - `screens/`
  - `widgets/`

## Project structure

```
lib/
  core/
    constants/
    theme/
    utils/
    widgets/
  models/
  providers/
  repositories/
  services/
  screens/
    auth/
    customer/
    owner/
  widgets/
firebase_rules/
  firestore.rules
  storage.rules
pubspec.yaml
README.md
```

## Setup Instructions

1. Install Flutter (latest stable) and configure for Android/iOS.
2. Run `flutter pub get`.
3. Create a Firebase project.
4. Add Android and/or iOS apps to Firebase.
5. Download and place `google-services.json` into `android/app/`.
6. Download and place `GoogleService-Info.plist` into `ios/Runner/`.
7. Enable Authentication methods:
   - Email/Password
   - Phone
   - Google Sign-In (optional)
8. Create Firestore collections:
   - `users`
   - `restaurants`
   - `food_items`
   - `orders`
   - `categories`
   - `notifications`
9. Deploy Firestore and Storage rules from `firebase_rules/`.
10. Run the app with `flutter run`.

## Example Firestore documents

### `users/{uid}`
```json
{
  "name": "Ananya Sharma",
  "email": "ananya@example.com",
  "phone": "+919876543210",
  "role": "customer",
  "profileImage": "https://...",
  "createdAt": "2026-05-06T10:00:00Z"
}
```

### `food_items/{itemId}`
```json
{
  "name": "Paneer Butter Masala",
  "description": "Creamy paneer curry with fresh spices.",
  "price": 249.0,
  "image": "https://...",
  "category": "Indian",
  "available": true,
  "createdBy": "ownerUid",
  "rating": 4.8,
  "isVeg": true
}
```

### `orders/{orderId}`
```json
{
  "userId": "customerUid",
  "restaurantId": "restaurantUid",
  "items": [
    {"itemId": "item1", "name": "Paneer Butter Masala", "price": 249.0, "quantity": 1, "imageUrl": "https://..."}
  ],
  "totalAmount": 286.45,
  "status": "pending",
  "address": "123 Main Street, Bangalore",
  "paymentMethod": "COD",
  "createdAt": "2026-05-06T10:12:00Z"
}
```

## Notes

- The app is designed with clean architecture and Riverpod state management.
- Use the `authStateProvider` and `currentUserRoleProvider` to guard routes across the mobile app.
- Replace placeholder data and add image upload flows in `StorageService` for production readiness.
