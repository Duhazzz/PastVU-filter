# PastVU-filter

# PastVU-filter — Что снято в сторону точки / Reverse Geosearch for PastVu

[🇷🇺 Русская версия](#-русская-версия) | [🇬🇧 English version](#-english-version)

---

## 🇷🇺 Русская версия

Интерактивный однофайловый веб-инструмент для обратного геопоиска исторических фотографий из архива [PastVu](https://pastvu.com) с интеграцией реестра памятников Челябинской области [pik174.ru](https://pik174.ru). Позволяет найти все архивные снимки, объектив которых был направлен в сторону выбранного здания, памятника или точки на карте.

🔗 **[Открыть онлайн-демо](https://github.io)** *(включите GitHub Pages в настройках репозитория, чтобы ссылка заработала)*

### 🎯 Зачем это нужно?

Стандартный поиск на карте PastVu отвечает на вопрос *«Что снято из этой точки?»*. Однако если нужно собрать все исторические ракурсы конкретного здания, площади или храма, которые попадали в кадр издалека или с соседних улиц, перебирать сотни маркеров вручную крайне неудобно.

**PastVU-filter** решает обратную задачу: вы указываете цель на карте, а инструмент находит все фотографии в заданном радиусе, направление съемки которых смотрит на этот объект.

### ✨ Основные возможности

* **Без установки и сборки:** Весь код приложения находится в одном HTML-файле — не требуется локальный сервер, бэкенд или API-ключи.
* **Кольцевая зона и сектор поиска:** Настройка минимальной («Не ближе») и максимальной дистанции съемки, а также ограничение поиска конкретным сектором. Границы кольца и сектора интерактивно перетягиваются прямо на карте.
* **Учет погрешности румбов:** В базе PastVu направление привязано к 8 румбам (С, СВ, В и т. д.), поэтому угловой допуск можно настраивать — от строгого (`±15°`) до очень широкого (`±45°`).
* **Фильтрация по времени:** Шкала лет (1826–2000 гг.) с поддержкой прокрутки колесиком мыши.
* **Визуализация ракурса:** Отрисовка линии и конуса взгляда для каждого найденного кадра.
* **Сравнение «Было / Стало»:** Быстрый переход к современному виду точки через спутниковые снимки (Esri), Яндекс.Панорамы и Google Street View.
* **База памятников рядом:** Отображение объектов культурного наследия поблизости по данным портала [pik174.ru](https://pik174.ru) (с фильтрацией по разделам) и поиск локаций через Nominatim (OpenStreetMap).

### 🚀 Запуск и требования

Установка не требуется: скачайте `index.html` из репозитория и откройте его в любом современном браузере.

> ⚠️ **Важно:** Инструмент не хранит базу фотографий офлайн. Для работы требуется **подключение к интернету** и доступность внешних сервисов — в первую очередь API [PastVu](https://pastvu.com) (для поиска и загрузки снимков), а также картографических серверов (OSM / Esri) и реестра [pik174.ru](https://pik174.ru).

### 🖱 Управление

* **Клик колесиком мыши по карте** — установить целевую точку (обычный левый клик оставлен стрелкам, чтобы случайно не сдвинуть круг).
* **Перетягивание границ на карте** — изменение радиуса кольца и углов сектора обзора.
* **Колесико мыши на слайдерах** — плавная настройка дистанции и годов.
* **Двойной клик по шкале лет** — сброс временного диапазона на «все годы».

---

## 🇬🇧 English version

An interactive, single-file web tool for reverse geosearch of historical photos from the [PastVu](https://pastvu.com) archive, integrated with the Chelyabinsk Region Cultural Heritage registry ([pik174.ru](https://pik174.ru)). It helps find all archival photos whose cameras were pointed toward a specific building, monument, or point on the map.

🔗 **[Live Demo](https://github.io)** *(enable GitHub Pages in repository settings to activate this link)*

### 🎯 Why use this?

Standard search on PastVu answers *"What was photographed from this spot?"*. However, if you want to find all historical angles of a specific building or landmark captured from a distance or neighboring streets, manually checking hundreds of markers is tedious.

**PastVU-filter** solves the reverse problem: you set a target point on the map, and the tool finds all photos within a specified radius facing that target.

### ✨ Key Features

* **No Installation or Build Step:** The entire app lives in a single HTML file—no local server, backend, or API keys required.
* **Ring Zone & Sector Filtering:** Set minimum ("Not closer than") and maximum distance, and narrow the search down to a specific directional sector. Drag ring edges and sector boundaries directly on the map.
* **Bearing Tolerance Control:** Since PastVu stores camera directions as 8 compass points (N, NE, E, etc.), you can adjust the angular tolerance from strict (`±15°`) to very wide (`±45°`).
* **Timeline Filter:** Filter photos by year (1826–2000) with mouse wheel support.
* **Line-of-Sight Visualization:** Renders direction lines and view cones on the map for matched photos.
* **Then vs. Now Comparison:** Instantly inspect the modern location via Esri Satellite imagery, Yandex Panoramas, and Google Street View.
* **Nearby Monuments Registry:** Fetches nearby cultural heritage sites from [pik174.ru](https://pik174.ru) (with category filtering) and includes location search powered by Nominatim (OpenStreetMap).

### 🚀 Quick Start & Requirements

No setup needed: download `index.html` from this repository and open it in any modern web browser.

> ⚠️ **Note:** This tool does not bundle an offline photo database. An **active internet connection** and availability of external services—primarily the [PastVu](https://pastvu.com) API (for querying and loading images), map tile providers (OSM / Esri), and [pik174.ru](https://pik174.ru)—are required for the app to function.

### 🖱 Controls

* **Middle-click on the map** — set the target point (left-click is reserved for photo arrows to prevent accidental target shifts).
* **Drag boundaries on the map** — adjust search radius and sector angles.
* **Mouse wheel over sliders** — fine-tune distance and year range.
* **Double-click on the year timeline** — reset to "all years".

---

## 🛠 Data & Services / Источники данных

* **Historical photos & metadata / Архив снимков:** [PastVu](https://pastvu.com)
* **Cultural heritage registry / Памятники истории и культуры:** [pik174.ru](https://pik174.ru)
* **Geocoding & search / Поиск мест:** [Nominatim / OpenStreetMap](https://openstreetmap.org)
* **Modern maps & street views / Современные карты и панорамы:** Esri World Imagery, Yandex Maps, Google Maps

## 📄 License / Лицензия

Historical images and monument records belong to their respective copyright holders via [PastVu](https://pastvu.com) and [pik174.ru](https://pik174.ru). The source code of this tool is licensed under the MIT License.
