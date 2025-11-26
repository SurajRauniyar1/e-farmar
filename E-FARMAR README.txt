🌾 e-Farmar – Agriculture Marketplace App

A Flutter + Firebase powered marketplace for buying & selling farm products.

<p align="center"> <img src="https://img.shields.io/badge/Flutter-3.x-blue?logo=flutter"> <img src="https://img.shields.io/badge/Firebase-Auth%20%7C%20Storage%20%7C%20Firestore-yellow?logo=firebase"> <img src="https://img.shields.io/badge/Provider-State%20Management-green"> <img src="https://img.shields.io/badge/Platform-Android-brightgreen?logo=android"> </p>
📘 Table of Contents

📌 App Overview

✨ Features

🛠 Tech Stack

📁 Project Structure

🚀 Installation & Setup

📱 Screenshots

📦 Build APK

🤝 Contributing

📄 License

📌 App Overview

e-Farmar is a mobile marketplace app created using Flutter.
It allows farmers, sellers, and customers to communicate, buy, and sell agricultural products easily.

✔ 40+ pre-loaded products
✔ Login via Email or Phone OTP
✔ Add to Cart, Messaging, Sell Product
✔ Clean and modern UI

✨ Features
🔐 Authentication

Login using Email + Password

Login using Phone Number + OTP

Firebase Auth with auto-login

🏠 Home Screen

40+ locally loaded products

Category filters

Product search

Product details screen

🛒 Cart Module

Add to cart

View all cart items

Total bill calculation

Increase/Decrease quantity

📤 Sell Your Product

Pick image from Gallery / Camera

Enter product details

New products appear instantly

💬 Messaging

Simple chat UI

Send/receive text messages

Auto-scroll

🛠 Tech Stack
Component	Technology
UI Framework	Flutter (Dart)
State Management	Provider
Backend	Firebase Auth
Local Data	Asset Images
Image Selection	image_picker
📁 Project Structure
lib/
│
├── main.dart
├── firebase_options.dart
│
├── providers/
│   └── app_state.dart
│
├── models/
│   ├── product.dart
│   ├── user.dart
│   └── post.dart
│
├── screens/
│   ├── login_choice_screen.dart
│   ├── login_email_screen.dart
│   ├── login_phone_screen.dart
│   ├── otp_verify_screen.dart
│   ├── register_screen.dart
│   ├── home_screen.dart
│   ├── cart_screen.dart
│   ├── messages_screen.dart
│   ├── profile_screen.dart
│   └── sell_product_screen.dart
│
└── assets/
    └── images/

🚀 Installation & Setup
🔧 Step 1 — Clone the Repo
git clone https://github.com/SurajRauniyar1/e-farmar/
cd e-farmar

📦 Step 2 — Install Dependencies
flutter pub get

🔥 Step 3 — Configure Firebase
flutterfire configure


This will generate:

lib/firebase_options.dart

▶️ Step 4 — Run the App
flutter run


	
	
📦 Build APK

To generate a release APK:

flutter build apk --release


APK output path:

build/app/outputs/flutter-apk/app-release.apk


You can share this APK to install on any Android phone.

🤝 Contributing

Pull requests are welcome.
For major changes, open an issue to discuss what you’d like to improve.

📄 License

This project is free to use for learning & development.