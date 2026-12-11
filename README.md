<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/showroom/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/showroom/banner-light.svg" />
  <img src="docs/showroom/banner-light.svg" width="100%" alt="TechBlog — Mobile Publishing and Podcast Client" />
</picture>

<p align="center">
  <a href="#visual-tour"><b>VISUAL TOUR ↓</b></a> &nbsp;·&nbsp;
  <a href="#features--stack"><b>FEATURES &amp; STACK ↓</b></a> &nbsp;·&nbsp;
  <a href="#project-structure"><b>STRUCTURE ↓</b></a> &nbsp;·&nbsp;
  <a href="#run-locally"><b>RUN LOCALLY ↓</b></a>
</p>

## Overview

**TechBlog** is a mobile tech-publishing and podcast client built during my Flutter learning path to practice **route-scoped dependency bindings (`GetX Bindings`)**, **rich HTML article rendering**, **multipart file picking**, **network image caching**, and **audio episode playback UI** in an RTL editorial layout.

---

## Visual Tour

Actual captures from the running Flutter application:

<p align="center">
  <img src="docs/showroom/splash.jpg" width="23%" alt="Minimal TechBlog splash screen" />
  <img src="docs/showroom/categories.jpg" width="24%" alt="Topic onboarding screen with multi-select interest chips" />
  <img src="docs/showroom/home.jpg" width="24%" alt="Editorial home feed with featured hero article, topic filters, and trending posts" />
  <img src="docs/showroom/article.jpg" width="24%" alt="Long-form HTML article reader with cover hero, tags, related posts, and share actions" />
</p>

<p align="center">
  <img src="docs/showroom/podcast.jpg" width="26%" alt="Podcast show view with timed episode list and persistent bottom transport controls" />
  <img src="docs/showroom/profile.jpg" width="26%" alt="Author profile and published content management menu" />
</p>

<p align="center">
  <sub>Top: Splash · Topic interest onboarding · Editorial home feed · HTML article reader<br/>Bottom: Podcast episode player UI · Author profile &amp; content management</sub>
</p>

---

## Features & Stack

- **Topic Onboarding & Personalization:** Multi-select interest chips persisted locally with `GetStorage` via `RegisterBinding`.
- **Rich HTML Article Reader:** Renders server-authored HTML articles cleanly on mobile with `flutter_widget_from_html`, paired with `cached_network_image`, related-article carousels, and native OS share sheets (`share_plus`).
- **Authoring & Cover Upload:** In-app draft editor (`ArticleManage` / `ArticlePostInfo`) supporting cover image selection via `file_picker`.
- **Podcast Episode View:** Episode list with timestamps and bottom playback transport controls.

| Concern | Packages |
| :--- | :--- |
| **Core & Bindings** | Flutter 3.x · Dart · `get 4.6` (`RegisterBinding`, `ArticleBinding`, `ManageBinding`, `FilePickerBinding`) · `get_storage` |
| **Networking & Media** | `dio 5.3` · `cached_network_image 3.3` · `file_picker` · `url_launcher` · `share_plus` |
| **Content & Localization** | `flutter_widget_from_html` · `flutter_svg` · `flutter_localizations` & `intl` (`Locale('fa', 'IR')`) |

---

## Project Structure

```text
lib/
├── common/
│   ├── binding.dart             # Feature-scoped GetX dependency bindings
│   └── route_page.dart          # Named route declarations
├── component/my_colors.dart     # Editorial palette & input theme tokens
├── view/
│   ├── splash_screen.dart
│   ├── choose_categories.dart
│   ├── register/                # Registration & interest selection flow
│   ├── main_screen/             # Home feed, podcast feed, and profile tabs
│   └── article/                 # HTML reader, filtered lists, and author draft manager
└── main.dart
```

---

## Run Locally

```bash
git clone https://github.com/Muhammad1831/TechBlog.git
cd TechBlog
flutter pub get
flutter run -d chrome
flutter run -d android
```

---

## License & Contact

Released under the [MIT License](LICENSE).  
**Muhammad Saleh** — [Email](mailto:Muhammadsaleh1831@gmail.com) · [LinkedIn](https://www.linkedin.com/in/muhammad-saleh-95a80427b) · [GitHub](https://github.com/Muhammad1831)
