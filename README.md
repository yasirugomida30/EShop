# 🛍️ EShop – Android Shopping Application

**EShop** is a native Android shopping application developed using Java. It provides a convenient online shopping experience with Firebase integration, product browsing, shopping cart management, order processing, and PayHere sandbox payment integration.

The application is designed with a user-friendly interface and modern Android development technologies.

---

## ✨ Features

- **User Authentication** – Email and password sign-up and sign-in using Firebase Authentication.
- **Product Browsing** – Browse available products and explore different categories.
- **Product Details** – View product information, attributes, and manage quantities.
- **Shopping Cart** – Add products, update quantities, and manage cart items.
- **Checkout** – Complete orders with shipping and billing details.
- **Online Payments** – PayHere sandbox payment integration.
- **Order Management** – Create and store customer orders using Cloud Firestore.
- **User Profile** – Manage profile information and upload profile images.
- **Wishlist** – Access wishlist screens.
- **Messages** – Access the messaging screen.
- **Settings** – Manage application settings.
- **Navigation** – Easy navigation using a navigation drawer and bottom navigation.

---

## 🛠️ Tech Stack

| Technology | Description |
|---|---|
| Java 11 | Primary programming language |
| Android SDK 36 | Android development platform |
| Minimum SDK 24 | Minimum Android version |
| Android Gradle Plugin 8.12.3 | Build system |
| Material Components | Modern UI components |
| View Binding | View interaction |
| Firebase Authentication | User authentication |
| Cloud Firestore | Cloud database |
| Firebase Storage | Image storage |
| Firebase Analytics | Application analytics |
| Glide | Image loading |
| Picasso | Image loading |
| PayHere Android SDK | Payment integration |
| Lombok | Boilerplate code reduction |
| Gson | JSON serialization and deserialization |

---

## 📂 Project Structure

```text
EShop/
│
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       │   └── lk/jiat/eshop/
│   │       │       ├── activity/
│   │       │       ├── adapter/
│   │       │       ├── fragment/
│   │       │       ├── model/
│   │       │       └── listener/
│   │       │
│   │       ├── res/
│   │       └── AndroidManifest.xml
│   │
│   └── google-services.json
│
├── gradle/
├── build.gradle
├── settings.gradle
├── gradlew
├── gradlew.bat
└── README.md
```

### Package Description

- **activity/** – Contains application activities and authentication screens.
- **adapter/** – Contains RecyclerView adapters for displaying application data.
- **fragment/** – Contains home, cart, checkout, category, and account screens.
- **model/** – Contains product, category, user, cart, and order model classes.
- **listener/** – Contains callback interfaces used for application communication.

---

## ⚙️ Requirements

Before running the project, ensure that you have installed:

- Android Studio
- Java Development Kit (JDK 11)
- Android SDK 36
- Android SDK Build Tools
- A Firebase account and project
- Android emulator or physical Android device

**Optional:**
- PayHere merchant account for payment testing.

---

## 🔥 Firebase Configuration

Follow these steps to configure Firebase:

1. Visit the [Firebase Console](https://console.firebase.google.com/).
2. Create a new Firebase project or select an existing project.
3. Register an Android application using the following application ID:

```text
lk.jiat.eshop
```

4. Download the `google-services.json` configuration file.
5. Place the file inside the app directory:

```text
app/google-services.json
```

6. Enable the following Firebase services:

   - Firebase Authentication
   - Cloud Firestore
   - Firebase Storage
   - Firebase Analytics

7. Enable **Email/Password** authentication in Firebase Authentication.

8. Configure Firestore and Storage security rules for development and production environments.

### Firestore Database Structure

The application uses the following Firestore collections and subcollections:

```text
products/
users/
    └── {uid}/
        ├── cart/
        └── orders/

categories/
```

The exact document fields and data structures are defined in the model classes inside:

```text
lk.jiat.eshop.model
```

---

## 💳 PayHere Payment Integration

EShop integrates the PayHere Android SDK to support online payment processing.

The application currently uses **PayHere Sandbox Mode** for development and payment testing.

Payment configuration is located in:

```text
CheckoutFragment.java
```

Before testing payments:

1. Configure your PayHere sandbox merchant credentials.
2. Update the development customer details.
3. Verify the payment initialization process.
4. Test successful and unsuccessful payment scenarios.

**Security Note:** Never consider credentials embedded in an Android application secure. For production deployment, payment initialization and sensitive merchant operations should be handled through a trusted backend server.

---

## 🚀 Installation & Setup

Follow these steps to run the EShop application:

**Step 1 – Clone the Repository**

```bash
git clone <your-repository-url>
```

**Step 2 – Open the Project**

Open the cloned project using Android Studio.

**Step 3 – Configure Firebase**

Add your `google-services.json` file inside the `app/` directory.

**Step 4 – Sync Gradle**

Allow Android Studio to complete Gradle synchronization and download the required dependencies.

**Step 5 – Run the Application**

Connect an Android device or start an emulator.

Select the `app` run configuration and click **Run**.

---

## 🏗️ Build the Application

You can also build and install the application using Gradle commands.

### Windows

Build the debug APK:

```powershell
.\gradlew.bat assembleDebug
```

Install the application:

```powershell
.\gradlew.bat installDebug
```

### macOS / Linux

Build the debug APK:

```bash
./gradlew assembleDebug
```

Install the application:

```bash
./gradlew installDebug
```

### APK Output Location

After a successful build, the debug APK will be available at:

```text
app/build/outputs/apk/debug/app-debug.apk
```

---

## 🧪 Testing

Run the following commands to execute application tests.

**Unit Tests**

```bash
./gradlew test
```

**Instrumented Android Tests**

```bash
./gradlew connectedAndroidTest
```

---

## 📝 Development Notes

- Application Name: EShop
- Package Name: `lk.jiat.eshop`
- Programming Language: Java 11
- Target Android SDK: 36
- Minimum Android SDK: 24
- Database: Cloud Firestore
- Authentication: Firebase Authentication
- Image Storage: Firebase Storage
- Payment Gateway: PayHere Sandbox
- Profile image storage location: `profile-images/`
- Firebase configuration is maintained locally in `app/google-services.json`.
- Wishlist and messaging screens may require additional backend implementation for complete functionality.

---

## 🔐 Security Considerations

- Configure appropriate Firebase Authentication settings.
- Apply secure Firestore and Storage security rules.
- Avoid exposing sensitive credentials in source code.
- Use backend verification for payment transactions.
- Validate customer input before processing orders.
- Use HTTPS for production network communication.

---

## 📄 License

No license file is currently included in this project. A suitable open-source or proprietary license should be added before public distribution.

---

## 👨‍💻 Developer

**EShop – Android Shopping Application**

Developed using Java and modern Android development technologies.

---

⭐ If you find this project useful, consider giving it a star on GitHub!
