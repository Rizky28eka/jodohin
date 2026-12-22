<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# Jodohin: dating app interface

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Jodohin is a dating app interface with four screens, a profile dashboard with stats, a Super Likes Me page, a matches grid and a messages list.

**Product form:** a mobile app for Android and iOS. It is a UI kit with sample profiles, not a dating service.

## Table of contents

- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Background

Dating apps rely on large photos, round avatars and progress rings. This project builds those as reusable widgets, such as opaque images, radial progress and profile cards, with a small style guide for colours and text.

## Features

**Screens**
- Profile dashboard with radial progress and info cards.
- Super Likes Me page.
- Matches grid.
- Messages list.

**Building blocks**
- Reusable widgets such as rounded and opaque images, narrow app bar and two-line items.
- Style guide for colours and text styles.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=2.18.6 <3.0.0`) |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.3 (Dart SDK `>=2.18.6 <3.0.0`). Flutter 3.10 and newer ship Dart 3, so raise the SDK constraint in `pubspec.yaml` first to build with a current Flutter.

### Run

```bash
git clone https://github.com/Rizky28eka/jodohin.git
cd jodohin
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
