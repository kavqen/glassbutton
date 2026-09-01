# GlassButton

A modern and customizable **Glassmorphism Button** for Android.

GlassButton provides a beautiful glass effect with customizable blur, transparency, border, shadow, icon, text, animation, and haptic feedback.

---

## ✨ Features

* Glassmorphism UI
* Custom glass styles
* Blur effect
* Glass transparency
* Custom corner radius
* Custom border
* Custom shadow
* Text customization
* Text background
* Icon support
* Icon position
* Press scale animation
* Haptic feedback
* UIKit initialization
* Light / Dark / System theme support
* XML support
* Kotlin support
* Java support
* AndroidX support

---

# 📦 Installation

Add the dependency to your module-level `build.gradle.kts`:

```kotlin
dependencies {
    implementation("io.github.kavqen:glassbutton:VERSION")
}
```

Replace `VERSION` with the latest version.

For example:

```kotlin
dependencies {
    implementation("io.github.kavqen:glassbutton:1.0.0")
}
```

---

# ⚙️ UIKit Initialization

GlassButton uses `UIKit` to initialize the glass UI system and theme mode.

Initialize `UIKit` **once** from your application's `Application` class.

> **Important:** Do not create another `Application` class if your project already has one. Add `UIKit.initialize()` to your existing `Application.onCreate()`.

---

## 🧑‍💻 Kotlin Initialization

Create or use your existing `Application` class:

```kotlin
package com.example.app

import android.app.Application
import com.kavqen.tool.UIKit
import com.kavqen.tool.core.GlassThemeMode

class MyApplication : Application() {

    override fun onCreate() {
        super.onCreate()

        UIKit.initialize(
            this,
            GlassThemeMode.SYSTEM
        )
    }
}
```

Register your `Application` class in `AndroidManifest.xml`:

```xml
<application
    android:name=".MyApplication"
    ...>
</application>
```

---

## ☕ Java Initialization

Create or use your existing `Application` class:

```java
package com.example.app;

import android.app.Application;

import com.kavqen.tool.UIKit;
import com.kavqen.tool.core.GlassThemeMode;

public class MyApplication extends Application {

    @Override
    public void onCreate() {
        super.onCreate();

        UIKit.INSTANCE.initialize(
            this,
            GlassThemeMode.SYSTEM
        );
    }
}
```

Register your `Application` class in `AndroidManifest.xml`:

```xml
<application
    android:name=".MyApplication"
    ...>
</application>
```

---

# 🎨 Theme Modes

GlassButton supports three theme modes:

```text
SYSTEM
LIGHT
DARK
```

### System

Follows the device's current system theme.

Kotlin:

```kotlin
UIKit.initialize(
    this,
    GlassThemeMode.SYSTEM
)
```

Java:

```java
UIKit.INSTANCE.initialize(
    this,
    GlassThemeMode.SYSTEM
);
```

### Light

Forces the glass UI to use light mode.

Kotlin:

```kotlin
UIKit.initialize(
    this,
    GlassThemeMode.LIGHT
)
```

Java:

```java
UIKit.INSTANCE.initialize(
    this,
    GlassThemeMode.LIGHT
);
```

### Dark

Forces the glass UI to use dark mode.

Kotlin:

```kotlin
UIKit.initialize(
    this,
    GlassThemeMode.DARK
)
```

Java:

```java
UIKit.INSTANCE.initialize(
    this,
    GlassThemeMode.DARK
);
```

---

# 🔧 Existing Application Class

If your application already has an `Application` class, simply add the initialization to it.

For example:

```kotlin
package com.example.app

import android.app.Application
import com.kavqen.tool.UIKit
import com.kavqen.tool.core.GlassThemeMode

class MyApplication : Application() {

    override fun onCreate() {
        super.onCreate()

        // Existing initialization
        // ...

        // GlassButton initialization
        UIKit.initialize(
            this,
            GlassThemeMode.SYSTEM
        )
    }
}
```

You only need **one** `Application` class.

---

# 🚀 Usage

## XML

Add `GlassButton` to your layout:

```xml
<?xml version="1.0" encoding="utf-8"?>

<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical">

    <io.github.kavqen.glassbutton.GlassButton
        android:id="@+id/glassButton"
        android:layout_width="220dp"
        android:layout_height="64dp"

        app:glassText="Get Started"
        app:glassTextSize="16sp"
        app:glassTextColor="@android:color/white"

        app:glassStyle="regular"
        app:glassBlur="20dp"
        app:glassRadius="32dp"
        app:glassAlpha="0.75"

        app:glassBorderWidth="1dp"
        app:glassBorderAlpha="0.35"

        app:glassShadowEnabled="true"
        app:glassShadowColor="@android:color/black"
        app:glassShadowAlpha="0.25"
        app:glassShadowRadius="12dp"
        app:glassShadowOffsetX="0dp"
        app:glassShadowOffsetY="6dp"

        app:glassPressScale="0.96"
        app:glassAnimationDuration="150"
        app:glassHaptic="true" />

</LinearLayout>
```

---

# 🧑‍💻 Kotlin

Import the class:

```kotlin
import io.github.kavqen.glassbutton.GlassButton
```

## Basic Usage

```kotlin
val btn = findViewById<GlassButton>(R.id.glassButton)

btn.setOnClickListener {
    // Button clicked
}
```

---

# 🎨 Kotlin API

## Text

```kotlin
btn.setGlassText("Get Started")
btn.setGlassTextSize(16f)
btn.setGlassTextColor(Color.WHITE)
```

---

## Text Background

```kotlin
btn.setGlassTextBackgroundColor(Color.WHITE)
btn.setGlassTextBackgroundAlpha(0.15f)
btn.setGlassTextBackgroundRadius(12f)
btn.setGlassTextBackgroundPaddingHorizontal(12f)
btn.setGlassTextBackgroundPaddingVertical(6f)
```

---

## Shadow

```kotlin
btn.setGlassShadowEnabled(true)
btn.setGlassShadowColor(Color.BLACK)
btn.setGlassShadowAlpha(0.25f)
btn.setGlassShadowRadius(12f)
btn.setGlassShadowOffsetX(0f)
btn.setGlassShadowOffsetY(6f)
```

---

## Icon

```kotlin
btn.setGlassIcon(R.drawable.ic_arrow_right)
btn.setGlassIconTint(Color.WHITE)
btn.setGlassIconSize(20f)
btn.setGlassIconSpacing(8f)
btn.setGlassIconPosition(GlassButton.IconPosition.END)
```

Available positions:

```text
START
END
TOP
BOTTOM
```

---

## Glass Style

```kotlin
btn.setGlassStyle(GlassButton.GlassStyle.REGULAR)
```

Available styles:

```text
REGULAR
THIN
THICK
TINTED
FILLED
CLEAR
```

---

## Glass

```kotlin
btn.setGlassBlur(20f)
btn.setGlassRadius(30f)
btn.setGlassAlpha(0.75f)

btn.setGlassBorderWidth(1f)
btn.setGlassBorderAlpha(0.35f)
```

---

## Animation

```kotlin
btn.setGlassPressScale(0.96f)
btn.setGlassAnimationDuration(150)
```

---

## Haptic Feedback

```kotlin
btn.setGlassHaptic(true)
```

---

# ⚡ Complete Kotlin Example

```kotlin
package com.example.app

import android.graphics.Color
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import io.github.kavqen.glassbutton.GlassButton

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        setContentView(R.layout.activity_main)

        val btn = findViewById<GlassButton>(R.id.glassButton)

        // Text
        btn.setGlassText("Get Started")
        btn.setGlassTextSize(16f)
        btn.setGlassTextColor(Color.WHITE)

        // Text Background
        btn.setGlassTextBackgroundColor(Color.WHITE)
        btn.setGlassTextBackgroundAlpha(0.15f)
        btn.setGlassTextBackgroundRadius(12f)
        btn.setGlassTextBackgroundPaddingHorizontal(12f)
        btn.setGlassTextBackgroundPaddingVertical(6f)

        // Shadow
        btn.setGlassShadowEnabled(true)
        btn.setGlassShadowColor(Color.BLACK)
        btn.setGlassShadowAlpha(0.25f)
        btn.setGlassShadowRadius(12f)
        btn.setGlassShadowOffsetX(0f)
        btn.setGlassShadowOffsetY(6f)

        // Icon
        btn.setGlassIcon(R.drawable.ic_arrow_right)
        btn.setGlassIconTint(Color.WHITE)
        btn.setGlassIconSize(20f)
        btn.setGlassIconSpacing(8f)
        btn.setGlassIconPosition(GlassButton.IconPosition.END)

        // Style
        btn.setGlassStyle(GlassButton.GlassStyle.REGULAR)

        // Glass
        btn.setGlassBlur(20f)
        btn.setGlassRadius(30f)
        btn.setGlassAlpha(0.75f)

        // Border
        btn.setGlassBorderWidth(1f)
        btn.setGlassBorderAlpha(0.35f)

        // Animation
        btn.setGlassPressScale(0.96f)
        btn.setGlassAnimationDuration(150)

        // Haptic
        btn.setGlassHaptic(true)

        // Click
        btn.setOnClickListener {
            // Handle click
        }
    }
}
```

---

# ☕ Java

Import the class:

```java
import io.github.kavqen.glassbutton.GlassButton;
```

## Basic Usage

```java
GlassButton btn = findViewById(R.id.glassButton);

btn.setOnClickListener(v -> {
    // Button clicked
});
```

---

# 🎨 Java API

## Text

```java
btn.setGlassText("Get Started");
btn.setGlassTextSize(16f);
btn.setGlassTextColor(Color.WHITE);
```

---

## Text Background

```java
btn.setGlassTextBackgroundColor(Color.WHITE);
btn.setGlassTextBackgroundAlpha(0.15f);
btn.setGlassTextBackgroundRadius(12f);
btn.setGlassTextBackgroundPaddingHorizontal(12f);
btn.setGlassTextBackgroundPaddingVertical(6f);
```

---

## Shadow

```java
btn.setGlassShadowEnabled(true);
btn.setGlassShadowColor(Color.BLACK);
btn.setGlassShadowAlpha(0.25f);
btn.setGlassShadowRadius(12f);
btn.setGlassShadowOffsetX(0f);
btn.setGlassShadowOffsetY(6f);
```

---

## Icon

```java
btn.setGlassIcon(R.drawable.ic_arrow_right);
btn.setGlassIconTint(Color.WHITE);
btn.setGlassIconSize(20f);
btn.setGlassIconSpacing(8f);
btn.setGlassIconPosition(GlassButton.IconPosition.END);
```

Available positions:

```text
START
END
TOP
BOTTOM
```

---

## Glass Style

```java
btn.setGlassStyle(GlassButton.GlassStyle.REGULAR);
```

Available styles:

```text
REGULAR
THIN
THICK
TINTED
FILLED
CLEAR
```

---

## Glass

```java
btn.setGlassBlur(20f);
btn.setGlassRadius(30f);
btn.setGlassAlpha(0.75f);

btn.setGlassBorderWidth(1f);
btn.setGlassBorderAlpha(0.35f);
```

---

## Animation

```java
btn.setGlassPressScale(0.96f);
btn.setGlassAnimationDuration(150);
```

---

## Haptic Feedback

```java
btn.setGlassHaptic(true);
```

---

# ⚡ Complete Java Example

```java
package com.example.app;

import android.graphics.Color;
import android.os.Bundle;

import androidx.appcompat.app.AppCompatActivity;

import io.github.kavqen.glassbutton.GlassButton;

public class MainActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        setContentView(R.layout.activity_main);

        GlassButton btn = findViewById(R.id.glassButton);

        // Text
        btn.setGlassText("Get Started");
        btn.setGlassTextSize(16f);
        btn.setGlassTextColor(Color.WHITE);

        // Text Background
        btn.setGlassTextBackgroundColor(Color.WHITE);
        btn.setGlassTextBackgroundAlpha(0.15f);
        btn.setGlassTextBackgroundRadius(12f);
        btn.setGlassTextBackgroundPaddingHorizontal(12f);
        btn.setGlassTextBackgroundPaddingVertical(6f);

        // Shadow
        btn.setGlassShadowEnabled(true);
        btn.setGlassShadowColor(Color.BLACK);
        btn.setGlassShadowAlpha(0.25f);
        btn.setGlassShadowRadius(12f);
        btn.setGlassShadowOffsetX(0f);
        btn.setGlassShadowOffsetY(6f);

        // Icon
        btn.setGlassIcon(R.drawable.ic_arrow_right);
        btn.setGlassIconTint(Color.WHITE);
        btn.setGlassIconSize(20f);
        btn.setGlassIconSpacing(8f);
        btn.setGlassIconPosition(GlassButton.IconPosition.END);

        // Style
        btn.setGlassStyle(GlassButton.GlassStyle.REGULAR);

        // Glass
        btn.setGlassBlur(20f);
        btn.setGlassRadius(30f);
        btn.setGlassAlpha(0.75f);

        // Border
        btn.setGlassBorderWidth(1f);
        btn.setGlassBorderAlpha(0.35f);

        // Animation
        btn.setGlassPressScale(0.96f);
        btn.setGlassAnimationDuration(150);

        // Haptic
        btn.setGlassHaptic(true);

        // Click
        btn.setOnClickListener(v -> {
            // Handle click
        });
    }
}
```

---

# 📋 XML Attributes

## Text

| Attribute        | Type      |
| ---------------- | --------- |
| `glassText`      | string    |
| `glassTextSize`  | dimension |
| `glassTextColor` | color     |

## Text Background

| Attribute                              | Type      |
| -------------------------------------- | --------- |
| `glassTextBackgroundColor`             | color     |
| `glassTextBackgroundAlpha`             | float     |
| `glassTextBackgroundRadius`            | dimension |
| `glassTextBackgroundPaddingHorizontal` | dimension |
| `glassTextBackgroundPaddingVertical`   | dimension |

## Shadow

| Attribute            | Type      |
| -------------------- | --------- |
| `glassShadowEnabled` | boolean   |
| `glassShadowColor`   | color     |
| `glassShadowAlpha`   | float     |
| `glassShadowRadius`  | dimension |
| `glassShadowOffsetX` | dimension |
| `glassShadowOffsetY` | dimension |

## Icon

| Attribute           | Type      |
| ------------------- | --------- |
| `glassIcon`         | reference |
| `glassIconTint`     | color     |
| `glassIconSize`     | dimension |
| `glassIconSpacing`  | dimension |
| `glassIconPosition` | enum      |

## Glass Style

| Value     | Description   |
| --------- | ------------- |
| `regular` | Regular glass |
| `thin`    | Thin glass    |
| `thick`   | Thick glass   |
| `tinted`  | Tinted glass  |
| `filled`  | Filled glass  |
| `clear`   | Clear glass   |

## Glass

| Attribute          | Type      |
| ------------------ | --------- |
| `glassBlur`        | dimension |
| `glassRadius`      | dimension |
| `glassAlpha`       | float     |
| `glassBorderWidth` | dimension |
| `glassBorderAlpha` | float     |

## Animation

| Attribute                | Type    |
| ------------------------ | ------- |
| `glassPressScale`        | float   |
| `glassAnimationDuration` | integer |
| `glassHaptic`            | boolean |

---

# 🎨 Different Styles

## Regular

```xml
app:glassStyle="regular"
```

## Thin

```xml
app:glassStyle="thin"
```

## Thick

```xml
app:glassStyle="thick"
```

## Tinted

```xml
app:glassStyle="tinted"
```

## Filled

```xml
app:glassStyle="filled"
```

## Clear

```xml
app:glassStyle="clear"
```

---

# 🖼️ Icon Positions

## Start

```xml
app:glassIconPosition="start"
```

## End

```xml
app:glassIconPosition="end"
```

## Top

```xml
app:glassIconPosition="top"
```

## Bottom

```xml
app:glassIconPosition="bottom"
```

---

# 🔧 Full XML Example

```xml
<?xml version="1.0" encoding="utf-8"?>

<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:gravity="center"
    android:orientation="vertical">

    <io.github.kavqen.glassbutton.GlassButton
        android:id="@+id/glassButton"
        android:layout_width="220dp"
        android:layout_height="64dp"

        app:glassText="Continue"
        app:glassTextSize="16sp"
        app:glassTextColor="@android:color/white"

        app:glassTextBackgroundColor="@android:color/white"
        app:glassTextBackgroundAlpha="0.12"
        app:glassTextBackgroundRadius="14dp"
        app:glassTextBackgroundPaddingHorizontal="14dp"
        app:glassTextBackgroundPaddingVertical="7dp"

        app:glassShadowEnabled="true"
        app:glassShadowColor="@android:color/black"
        app:glassShadowAlpha="0.25"
        app:glassShadowRadius="12dp"
        app:glassShadowOffsetX="0dp"
        app:glassShadowOffsetY="6dp"

        app:glassIcon="@drawable/ic_arrow_right"
        app:glassIconTint="@android:color/white"
        app:glassIconSize="20dp"
        app:glassIconSpacing="8dp"
        app:glassIconPosition="end"

        app:glassStyle="regular"

        app:glassBlur="20dp"
        app:glassRadius="32dp"
        app:glassAlpha="0.75"

        app:glassBorderWidth="1dp"
        app:glassBorderAlpha="0.35"

        app:glassPressScale="0.96"
        app:glassAnimationDuration="150"
        app:glassHaptic="true" />

</LinearLayout>
```

---

# 📱 Requirements

* Android
* AndroidX
* Kotlin or Java
* Gradle
* Android SDK

---

# 🧩 Package

GlassButton is available through Maven Central:

```text
io.github.kavqen:glassbutton:1.0.0
```

---

# 🤝 Contributing

Contributions are welcome!

1. Fork this repository.
2. Create a new branch.
3. Make your changes.
4. Test your changes.
5. Commit your changes.
6. Open a Pull Request.

---

# 📄 License

Copyright © 2026 Kavqen

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this project except in compliance with the License.

You may obtain a copy of the License at:

https://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.

See the License for the specific language governing permissions and
limitations under the License.

## Apache License 2.0

This project is licensed under the **Apache License 2.0**.

See the [`LICENSE`](LICENSE) file for the complete license text.

---

# ⭐ Support

If you like **GlassButton**, please give the repository a ⭐ on GitHub.

Repository:

https://github.com/kavqen/glassbutton

---

Made with KAVQEN for Android developers.
