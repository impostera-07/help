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
# Experiment 3: Responsive UI, Media Queries and Breakpoints in Flutter

## 3(a) Design a Responsive UI That Adapts to Different Screen Sizes

### Aim
To design a responsive user interface in Flutter that automatically adjusts its layout according to different screen sizes such as mobile, tablet and desktop.

### Theory
Responsive UI is a design approach in which the application layout automatically adjusts according to the available screen size.

- Mobile: Displays items in one column.
- Tablet: Displays items in two columns.
- Desktop: Displays items in three columns.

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
      debugShowCheckedModeBanner: false,
      home: HomePage(),
    );
  }
}

class HomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text("Responsive UI"),
        backgroundColor: Colors.blue,
      ),

      body: LayoutBuilder(
        builder: (context, constraints) {

          int columns = 1;

          if (constraints.maxWidth >= 600) {
            columns = 2;
          }

          if (constraints.maxWidth >= 900) {
            columns = 3;
          }

          return GridView.count(
            crossAxisCount: columns,
            padding: EdgeInsets.all(15),
            crossAxisSpacing: 10,
            mainAxisSpacing: 10,

            children: [
              Card(
                color: Colors.blue[100],
                child: Center(child: Text("Home")),
              ),

              Card(
                color: Colors.green[100],
                child: Center(child: Text("About")),
              ),

              Card(
                color: Colors.orange[100],
                child: Center(child: Text("Services")),
              ),

              Card(
                color: Colors.purple[100],
                child: Center(child: Text("Contact")),
              ),
            ],
          );
        },
      ),
    );
  }
}
```

### Explanation

1. **MaterialApp:** Creates the main Flutter application.
2. **Scaffold:** Provides the basic screen structure.
3. **AppBar:** Displays the application title.
4. **LayoutBuilder:** Checks the available screen width.
5. **GridView.count:** Arranges items in multiple columns.
6. **crossAxisCount:** Controls the number of columns.
7. **Card:** Displays content inside separate cards.

### Output

- Mobile screen: 1 column.
- Tablet screen: 2 columns.
- Desktop screen: 3 columns.

### Result
Successfully designed a responsive Flutter UI that adapts to different screen sizes.

---

## 3(b) Implement Media Queries and Breakpoints for Responsiveness

### Aim
To implement MediaQuery and breakpoints in Flutter to identify screen sizes and change the user interface accordingly.

### Theory

**MediaQuery:** It is used to get information about the device screen, such as width and height.

**Breakpoints:** These are specific screen width values at which the application layout changes.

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
      debugShowCheckedModeBanner: false,
      home: HomePage(),
    );
  }
}

class HomePage extends StatelessWidget {
  @override
  Widget build(BuildContext context) {

    double width = MediaQuery.of(context).size.width;
    double height = MediaQuery.of(context).size.height;

    String device;
    double fontSize;

    if (width < 600) {
      device = "Mobile Screen";
      fontSize = 20;
    }
    else if (width < 900) {
      device = "Tablet Screen";
      fontSize = 30;
    }
    else {
      device = "Desktop Screen";
      fontSize = 40;
    }

    return Scaffold(
      appBar: AppBar(
        title: Text("MediaQuery Example"),
        backgroundColor: Colors.blue,
      ),

      body: Center(
        child: Container(
          width: width * 0.8,
          height: height * 0.3,
          color: Colors.blue[100],

          child: Column(
            mainAxisAlignment: MainAxisAlignment.center,
            children: [
              Text(
                device,
                style: TextStyle(
                  fontSize: fontSize,
                  fontWeight: FontWeight.bold,
                ),
              ),

              SizedBox(height: 15),

              Text("Width: ${width.toStringAsFixed(0)}"),

              Text("Height: ${height.toStringAsFixed(0)}"),
            ],
          ),
        ),
      ),
    );
  }
}
```

### Explanation

1. **MediaQuery.of(context):** Gets device screen information.
2. **size.width:** Gets the screen width.
3. **size.height:** Gets the screen height.
4. **if-else:** Checks the screen width.
5. **fontSize:** Changes text size according to screen size.
6. **Container:** Creates a responsive box.
7. **width * 0.8:** Uses 80% of the available screen width.

### Breakpoint Table

| Screen Width | Device Type | Font Size |
|---|---|---|
| Below 600 px | Mobile | 20 |
| 600–899 px | Tablet | 30 |
| 900 px and above | Desktop | 40 |

### Result
Successfully implemented MediaQuery and breakpoints to create a responsive Flutter application.

---

## Difference Between MediaQuery and LayoutBuilder

| MediaQuery | LayoutBuilder |
|---|---|
| Gets device screen information | Gets available widget space |
| Uses `MediaQuery.of(context)` | Uses `LayoutBuilder` |
| Provides width and height | Provides layout constraints |
| Useful for screen-based responsiveness | Useful for parent-space-based responsiveness |

## Technologies Used

- Flutter
- Dart
- Visual Studio Code

## How to Run

1. Create a Flutter project:

```bash
flutter create myapp
```

2. Open the project:

```bash
cd myapp
```

3. Replace the code in `lib/main.dart` with the required program.

4. Run the application:

```bash
flutter run
```

To run in Chrome:

```bash
flutter run -d chrome
```
# Experiment 4: REST API Integration in Flutter

## 4(a) Fetch Data from a REST API

### Aim
To fetch data from a REST API using Flutter and display the server response.

### Theory
A REST API allows an application to communicate with a server and exchange data.

Common HTTP methods:
- GET – Fetches data from a server.
- POST – Sends data to a server.
- PUT – Updates existing data.
- DELETE – Deletes data from a server.

The HTTP package is used in Flutter to send API requests.

### Step 1: Install HTTP Package

Run the following command in the terminal:

```bash
flutter pub add http
```

### Program

```dart
import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      home: HomePage(),
    );
  }
}

class HomePage extends StatefulWidget {
  @override
  State<HomePage> createState() => _HomePageState();
}

class _HomePageState extends State<HomePage> {

  List users = [];

  Future<void> fetchData() async {

    final response = await http.get(
      Uri.parse('https://jsonplaceholder.typicode.com/users'),
    );

    if (response.statusCode == 200) {
      setState(() {
        users = jsonDecode(response.body);
      });
    }
  }

  @override
  void initState() {
    super.initState();
    fetchData();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text("REST API Example"),
      ),

      body: Center(
        child: users.isEmpty
            ? CircularProgressIndicator()
            : Text("Data fetched successfully: ${users.length} users"),
      ),
    );
  }
}
```

### Explanation

1. **http package:** Used to send HTTP requests.
2. **http.get():** Fetches data from the API.
3. **Uri.parse():** Converts the API URL into a URI.
4. **response.statusCode:** Checks whether the request was successful.
5. **response.body:** Contains the data returned by the server.
6. **jsonDecode():** Converts JSON data into Dart objects.
7. **setState():** Updates the UI when data changes.
8. **initState():** Calls the API when the screen loads.

### Result
Successfully fetched user data from a REST API using Flutter.

---

## 4(b) Display the Fetched Data in a Meaningful Way in the UI

### Aim
To display the data fetched from a REST API in a meaningful and user-friendly format using Flutter widgets.

### Theory
After fetching data from an API, Flutter provides different widgets to display the information:

- **ListView.builder:** Displays data in a scrollable list.
- **Card:** Displays information inside separate cards.
- **ListTile:** Organizes information into title and subtitle.
- **Text:** Displays user information.
- **CircularProgressIndicator:** Shows the loading status.

### Program

```dart
import 'dart:convert';
import 'package:flutter/material.dart';
import 'package:http/http.dart' as http;

void main() {
  runApp(MyApp());
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      home: UserPage(),
    );
  }
}

class UserPage extends StatefulWidget {
  @override
  State<UserPage> createState() => _UserPageState();
}

class _UserPageState extends State<UserPage> {

  List users = [];
  bool loading = true;

  Future<void> fetchUsers() async {

    final response = await http.get(
      Uri.parse('https://jsonplaceholder.typicode.com/users'),
    );

    if (response.statusCode == 200) {
      setState(() {
        users = jsonDecode(response.body);
        loading = false;
      });
    } else {
      setState(() {
        loading = false;
      });
    }
  }

  @override
  void initState() {
    super.initState();
    fetchUsers();
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(
        title: Text("User Details"),
        backgroundColor: Colors.blue,
      ),

      body: loading
          ? Center(child: CircularProgressIndicator())
          : users.isEmpty
              ? Center(child: Text("No data available"))
              : ListView.builder(
                  itemCount: users.length,

                  itemBuilder: (context, index) {

                    return Card(
                      margin: EdgeInsets.all(10),

                      child: ListTile(
                        leading: CircleAvatar(
                          child: Text(
                            users[index]['id'].toString(),
                          ),
                        ),

                        title: Text(
                          users[index]['name'],
                        ),

                        subtitle: Column(
                          crossAxisAlignment: CrossAxisAlignment.start,
                          children: [
                            Text(users[index]['email']),
                            Text(users[index]['phone']),
                          ],
                        ),
                      ),
                    );
                  },
                ),
    );
  }
}
```

### Explanation

1. **ListView.builder:** Displays multiple users in a scrollable list.
2. **itemCount:** Specifies the number of items.
3. **itemBuilder:** Creates each list item dynamically.
4. **Card:** Displays each user's details inside a card.
5. **ListTile:** Organizes user information.
6. **CircleAvatar:** Displays the user ID inside a circle.
7. **CircularProgressIndicator:** Displays a loading animation.
8. **setState():** Refreshes the screen with fetched data.

### Output
The application displays user details such as:
- User ID
- User Name
- Email Address
- Phone Number

### Result
Successfully fetched data from a REST API and displayed it in a meaningful format using Flutter widgets.

---

## Difference Between 4(a) and 4(b)

| 4(a) Fetch API Data | 4(b) Display API Data |
|---|---|
| Fetches data from the API | Displays fetched data |
| Uses HTTP GET | Uses ListView.builder |
| Uses jsonDecode() | Uses Card and ListTile |
| Receives server response | Shows information on screen |

## Technologies Used

- Flutter
- Dart
- HTTP Package
- REST API
- JSON
- Visual Studio Code

## API Used

JSONPlaceholder: https://jsonplaceholder.typicode.com/users

## How to Run

1. Create a Flutter project:

```bash
flutter create myapp
```

2. Open the project:

```bash
cd myapp
```

3. Install the HTTP package:

```bash
flutter pub add http
```

4. Replace the code in `lib/main.dart` with the required program.

5. Run the application:

```bash
flutter run
```

To run in Chrome:

```bash
flutter run -d chrome
```
