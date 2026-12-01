# Experiment 2: Flutter Widgets and Layout Structures

## 2(a) Explore Various Flutter Widgets (Text, Image, Container, etc.)

### Aim
To explore and implement different Flutter widgets such as Text, Image, Container, Icon, and ElevatedButton.

### Theory
Widgets are the basic building blocks of Flutter applications. They are used to create the user interface and define how elements appear on the screen.

### Program

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          title: Text("Flutter Widgets"),
        ),
        body: Center(
          child: Column(
            children: [
              Text(
                "Hello Flutter",
                style: TextStyle(fontSize: 25),
              ),

              Container(
                height: 100,
                width: 100,
                color: Colors.blue,
                child: Center(
                  child: Text(
                    "Container",
                    style: TextStyle(color: Colors.white),
                  ),
                ),
              ),

              Icon(
                Icons.home,
                size: 50,
                color: Colors.green,
              ),

              ElevatedButton(
                onPressed: () {
                  print("Button Clicked");
                },
                child: Text("Click Me"),
              ),

              Image.network(
                "https://picsum.photos/150",
                height: 100,
                width: 100,
              ),
            ],
          ),
        ),
      ),
    );
  }
}
```

### Explanation

- **Text:** Displays text on the screen.
- **Container:** Creates a box with height, width, color, and decoration.
- **Icon:** Displays predefined icons.
- **ElevatedButton:** Creates a clickable button.
- **Image.network:** Displays an image from an internet URL.
- **Column:** Arranges widgets vertically.
- **Scaffold:** Provides the basic screen structure.

### Output
The application displays a text, a blue container, a green home icon, a button, and an image.

### Result
Successfully implemented and explored different Flutter widgets.

---

## 2(b) Implement Different Layout Structures Using Row, Column, and Stack Widgets

### Aim
To implement different layout structures in Flutter using Row, Column, and Stack widgets.

### Theory

Flutter provides layout widgets to arrange UI elements on the screen.

1. **Row:** Arranges widgets horizontally (left to right).
2. **Column:** Arranges widgets vertically (top to bottom).
3. **Stack:** Places widgets on top of one another (overlapping).

### Program

```dart
import 'package:flutter/material.dart';

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: Scaffold(
        appBar: AppBar(
          title: Text("Flutter Layouts"),
        ),

        body: Column(
          children: [

            // Row Layout
            Text("Row Example"),

            Row(
              mainAxisAlignment: MainAxisAlignment.spaceEvenly,
              children: [
                Text("One"),
                Text("Two"),
                Text("Three"),
              ],
            ),

            SizedBox(height: 30),

            // Column Layout
            Text("Column Example"),

            Column(
              children: [
                Text("Apple"),
                Text("Banana"),
                Text("Orange"),
              ],
            ),

            SizedBox(height: 30),

            // Stack Layout
            Text("Stack Example"),

            Stack(
              children: [
                Container(
                  height: 150,
                  width: 150,
                  color: Colors.blue,
                ),

                Container(
                  height: 75,
                  width: 75,
                  color: Colors.red,
                ),
              ],
            ),
          ],
        ),
      ),
    );
  }
}
```

### Explanation

**1. Row Widget**
- Arranges children horizontally.
- Uses `mainAxisAlignment` to control horizontal spacing.

**2. Column Widget**
- Arranges children vertically.
- Used to display elements one below another.

**3. Stack Widget**
- Places multiple widgets on top of each other.
- The last child appears above the previous children.

### Difference Between Row, Column, and Stack

| Widget | Arrangement | Usage |
|---|---|---|
| Row | Horizontal | Side-by-side elements |
| Column | Vertical | Elements one below another |
| Stack | Overlapping | Layered elements |

### Result
Successfully implemented different Flutter layout structures using Row, Column, and Stack widgets.

---

## Technologies Used
- Flutter
- Dart
- Visual Studio Code
- Android Studio (optional for web execution)

## How to Run

1. Install Flutter SDK.
2. Create a Flutter project:

```bash
flutter create myapp
```

3. Open the project:

```bash
cd myapp
```

4. Replace the code in `lib/main.dart` with the required program.
5. Run the application:

```bash
flutter run
```

For Chrome:

```bash
flutter run -d chrome
```
