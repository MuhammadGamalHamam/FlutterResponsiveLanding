# FlutterResponsiveLanding

> A responsive landing page for a beauty store that adapts to desktop, tablet and mobile - built with Flutter for web.

![Flutter](https://img.shields.io/badge/Flutter-Dart%202-02569B)
![Web](https://img.shields.io/badge/Platform-Web-0175C2)
![Layout](https://img.shields.io/badge/Layout-Responsive-000000)

## What is it?

A Flutter web landing page for "Peta Beauty", a makeup store: one page whose header, hero and footer adapt to the screen size - desktop layout with text and image side by side, tablet in between, and a stacked mobile layout with a hamburger menu and drawer.

## Features

- Responsive layout with three breakpoints: mobile under 650px, tablet 650-1300px, desktop 1300px and above
- Header with logo, nav items (Home, Donate, Contact Us, Login, Shop) and a hamburger menu on mobile
- Hero section with headline, subtitle and two call-to-action buttons, image beside the text on desktop and above it on mobile
- Footer that switches between a desktop row and a mobile column layout
- Side menu drawer on mobile with the same nav items
- Google Fonts (Poppins and Reenie Beanie) throughout

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Flutter (Dart 2, SDK `>=2.7.0 <3.0.0`) |
| Layout | Custom `Responsive` widget (LayoutBuilder / MediaQuery) |
| Fonts | `google_fonts` 1.1.0 |
| Icons | `cupertino_icons` 1.0.2 |

## Getting started

**Prerequisites:** Flutter (Dart 2 era).

```bash
git clone https://github.com/MuhammadGamalHamam/FlutterResponsiveLanding.git
cd FlutterResponsiveLanding
flutter pub get
flutter run -d chrome
```

## Project structure

```
lib/
  main.dart          # Entry point, theme (Poppins), home HomeScreen
  responsive.dart    # Breakpoints: mobile <650, tablet 650-1300, desktop >=1300
  constants.dart     # Colors, padding, font weights
  components/        # Header, SideMenu, Footer, MainButton, NavItem
  screens/home/      # Home screen + hero (jumbotron) section
assets/images/       # logo.png, main.png (hero image)
web/                 # Web shell (index.html, manifest, favicon)
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
