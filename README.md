# Activity 7: ListView and Scrolling

## Introduction

This Flutter application demonstrates how to create a scrollable list using the ListView widget.
It displays a list of items (in this case, fruit names) that users can scroll through vertically.
This activity helps learners understand how to dynamically build list items using ListView.builder() and apply simple styling to each item.

## Features
- Displays at least 10 items using a scrollable list.
- Uses ListView.builder() to generate items efficiently.
- Each item is presented inside a Card widget for better design.
- Includes ListTile with a leading icon (CircleAvatar), a title, and a subtitle.
- Demonstrates the use of layout, padding, and text styling.

## How the App Works
1. The app starts with the main() function, which runs the MyApp widget.
2. MyApp builds a MaterialApp containing the ListViewExample screen.
3. Inside the ListViewExample widget:
    - A list of fruits is defined in a List<String> variable.
    - The app uses Scaffold to structure the page with an AppBar and a scrollable body.
4. The body contains a ListView.builder() that:
    - Automatically builds list items based on the number of elements in the list.
    - Wraps each item in a Card widget for visual separation.
    - Displays each fruit name inside a ListTile with:
        - A CircleAvatar showing the first letter of the fruit.
        - A title showing the fruit’s name.
        - A subtitle that labels the item number.
5. The list is scrollable by default, allowing users to view all 10 fruits.

---

- Developed by: Janlee Estoy
- Course: Computer Engineering
- Activity: 7 — ListView and Scrolling
