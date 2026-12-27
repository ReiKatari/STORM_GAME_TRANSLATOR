<p align="center">
  <img src="logo.png" alt="STORM GAME TRANSLATOR" width="128" height="128"/>
</p>

<h1 align="center">STORM GAME TRANSLATOR</h1>

<p align="center">
  <img src="https://img.shields.io/badge/%D0%AF%D0%B7%D1%8B%D0%BA-TypeScript_%26_Rust-3b82f6?style=for-the-badge&logo=typescript&logoColor=white" alt="Язык TypeScript & Rust"/>
  <img src="https://img.shields.io/badge/%D0%A0%D0%B0%D0%BC%D0%BA%D0%B0_%D0%BF%D1%80%D0%B8%D0%BB%D0%BE%D0%B6%D0%B5%D0%BD%D0%B8%D1%8F-Tauri_%26_Tokio-f97316?style=for-the-badge&logo=rust&logoColor=white" alt="Рамка приложения Tauri & Tokio"/>
  <img src="https://img.shields.io/badge/%D0%9C%D0%BE%D0%B4%D1%83%D0%BB%D0%B8_%D0%B8_OCR-Python_%26_C%2B%2B_Native-10b981?style=for-the-badge&logo=python&logoColor=white" alt="Модули и OCR Python & C++ Native"/>
  <img src="https://img.shields.io/badge/%D0%9F%D0%BB%D0%B0%D1%82%D1%84%D0%BE%D1%80%D0%BC%D0%B0-Windows_10_%2F_11_x64-06b6d4?style=for-the-badge" alt="Платформа Windows 10 / 11 x64"/>
  <img src="https://img.shields.io/badge/AI_%D0%B8_OCR-Ollama_%2B_Tesseract-8b5cf6?style=for-the-badge" alt="AI и OCR Ollama + Tesseract"/>
  <img src="https://img.shields.io/badge/%D0%A5%D1%80%D0%B0%D0%BD%D0%B8%D0%BB%D0%B8%D1%89%D0%B5_%D0%B8_%D0%BA%D1%8D%D1%88-SQLite_%2B_Moka_%2B_AES--256-6366f1?style=for-the-badge" alt="Хранилище и кэш SQLite + Moka + AES-256"/>
  <img src="https://img.shields.io/badge/%D0%A0%D0%B5%D0%B6%D0%B8%D0%BC_%D1%80%D0%B0%D0%B1%D0%BE%D1%82%D1%8B-%D0%9E%D1%84%D0%BB%D0%B0%D0%B9%D0%BD_LLM_%D0%B8_%D0%BE%D0%B2%D0%B5%D1%80%D0%BB%D0%B5%D0%B9-ec4899?style=for-the-badge" alt="Режим работы Офлайн LLM и оверлей"/>
</p>

## Описание

**STORM GAME TRANSLATOR** - интеллектуальная десктопная система для распознавания (OCR) и перевода видеоигр, эмуляторов и визуальных новелл в реальном времени и на уровне файлов. Приложение объединяет фронтенд на базе Next.js, React, TypeScript и Tailwind CSS с нативным бэкендом на Rust (Tauri, Tokio, SQLite), Python-модулями и C/C++ компонентами, обеспечивая экранный захват диалогов, вывод перевода в прозрачном click-through оверлее, управление библиотекой игр (включая обнаружение Steam), патчинг ресурсов и автономный AI-перевод через локальные языковые модели Ollama и Llama.cpp, а также внешние движки DeepL, LibreTranslate и Google Translate.

<details>
<summary><strong>Скриншоты интерфейса</strong></summary>

<p align="center">
  <img src="docs/sito/images/screenshot-community.png" alt="Раздел сообщества и обмена переводами в веб-документации" width="900"/>
</p>
<p align="center">
  <img src="docs/sito/images/screenshot-dashboard.png" alt="Главная панель управления проектами перевода на сайте" width="900"/>
</p>
<p align="center">
  <img src="docs/sito/images/screenshot-library.png" alt="Библиотека игр и профилей локализации в документации" width="900"/>
</p>
<p align="center">
  <img src="docs/sito/images/screenshot-ollama.png" alt="Настройка локальных моделей Ollama на промо-странице" width="900"/>
</p>
<p align="center">
  <img src="docs/sito/old/images/screenshot-library.png" alt="Предыдущая версия интерфейса библиотеки игр" width="900"/>
</p>
<p align="center">
  <img src="docs/sito/old/images/screenshot-patcher.png" alt="Модуль патчинга игровых ресурсов в раннем интерфейсе" width="900"/>
</p>
<p align="center">
  <img src="docs/sito/old/images/screenshot-translator.png" alt="Рабочее пространство переводчика в ранней редакции" width="900"/>
</p>
<p align="center">
  <img src="images/screenshot-community.png" alt="Вкладка сообщества и пользовательских переводов" width="900"/>
</p>
<p align="center">
  <img src="images/screenshot-dashboard.png" alt="Главный экран статистики и быстрого старта" width="900"/>
</p>
<p align="center">
  <img src="images/screenshot-library.png" alt="Библиотека обнаруженных игр и подключенных профилей" width="900"/>
</p>
<p align="center">
  <img src="images/screenshot-ollama.png" alt="Панель конфигурации локальных LLM через Ollama" width="900"/>
</p>
<p align="center">
  <img src="screenshots/dashboard.png" alt="Десктопная панель управления STORM GAME TRANSLATOR" width="900"/>
</p>

</details>

## Происхождение и форки

Оригинальная разработка в составе экосистемы десктопных утилит **STORM SOFT**, развившаяся в полнофункциональную платформу с гибридной архитектурой (Next.js + Tauri/Rust + Python + нативные модули C/C++).

## Описание технологического стека

- **Фронтенд и UI**: TypeScript, React, Next.js, Tailwind CSS и прозрачный click-through оверлей поверх игровых окон.
- **Нативный бэкенд и рантайм**: Rust (Tauri, Tokio async runtime), локальная БД SQLite (SQLx), кэш Moka, поиск игр Steam (steamlocate), криптография Argon2 и AES-256.
- **Скрипты и нативные расширения**: Python-модули, заголовочные файлы C/C++ и сборка нативных аддонов через node-gyp.
- **Распознавание текста (OCR)**: Tesseract OCR и Windows Media OCR Engine.
- **AI и движки перевода**: Ollama API, Llama.cpp, LibreTranslate, DeepL API и Google Translate Engine.
- **Тестирование и контроль качества**: Vitest для модульных тестов и Playwright для сквозного E2E-тестирования.

## Ключевые возможности

- **Экранный захват выбранной области**: Наведение рамки захвата на диалоговые окна игр, эмуляторов и визуальных новелл с автоматическим отслеживанием субтитров и распознаванием через Tesseract OCR и Windows Media OCR Engine.
- **Прозрачный оверлей поверх игры**: Отображение переведенного текста в настраиваемом прозрачном окне (Transparent Click-through Overlay) без потери фокуса и прерывания игрового процесса.
- **Локальные нейросети и гибридные движки**: Полностью автономный перевод без интернета через Ollama API и Llama.cpp, а также поддержка LibreTranslate, DeepL API и Google Translate Engine.
- **Библиотека игр, патчер и рабочее пространство переводчика**: Автоматическое обнаружение установленных игр через Steam, единая панель управления проектами, модуль патчинга и вкладка сообщества для обмена переводами.
- **Многоязычный перевод и защита данных**: Распознавание и перевод с японского, английского, китайского, корейского и других языков на русский с локальным кэшированием (Moka), базой SQLite и шифрованием чувствительных данных (Argon2, AES-256).
- **Фоновая интеграция с рабочим столом**: Системный трей, нативные диалоги, уведомления, проверка обновлений и нативные аддоны (node-gyp) для быстрой работы в среде Windows.

## Поддерживаемые платформы и форматы

- **Операционные системы**: Windows 10 и Windows 11 (x64) с нативной поддержкой системного трея, уведомлений и Windows Media OCR Engine.
- **Целевые среды**: Окна ПК-игр (включая библиотеку Steam), консольные эмуляторы и визуальные новеллы с оконным или безрамочным выводом для оверлея.
- **AI-инфраструктура**: Локальные серверы Ollama и Llama.cpp, а также облачные и локальные сервисы LibreTranslate, DeepL API и Google Translate Engine.

## Установка и запуск

- **Готовая сборка из Releases**: Скачайте инсталлятор `STORM_GAME_TRANSLATOR_Setup.exe` или портативный архив `STORM_GAME_TRANSLATOR_Portable.zip` из раздела **Releases** и распакуйте или установите приложение.
- **Первый запуск и настройка**: Запустите приложение, при необходимости подключите локальный сервер Ollama или выберите офлайн/онлайн движок перевода, укажите область захвата экрана и откройте оверлей поверх игры.
- **Сборка и запуск из исходного кода**: Установите зависимости Node.js и инструментарий Rust/Python, выполните `npm install` и запустите среду разработки командой `npm run dev` или соберите нативный пакет командой `npm run build:tauri`.
- **Тестирование**: Для проверки модулей и интерфейсных сценариев используйте `npm run test:run` (Vitest) и `npm run test:e2e` (Playwright).

## Благодарности

- **Программы и утилиты**: Ray Smith и команда Tesseract OCR (Google), Georgi Gerganov и команда Llama.cpp, Jeffrey Morgan и команда Ollama, а также разработчики LibreTranslate.
- **Технологии и библиотеки**: Tauri, Next.js, React, Tailwind CSS, Tokio, SQLx (SQLite), Moka, Steamlocate, Reqwest, Argon2 и AES, Playwright и Vitest.
- **Форматы и сервисы**: Windows Media OCR Engine, Ollama API, DeepL API, Google Translate Engine и интеграция библиотеки игр Steam.
- **Дизайн-система и экосистема**: Архитектура и утилиты экосистемы STORM SOFT.

## Локализация и описание на 16 языках

<details>
<summary><strong>Deutsch</strong></summary>

<div>

**Intelligentes KI-System fuer Echtzeit-OCR-Erkennung und Uebersetzung von Videospielen, Emulatoren und Visual Novels.**

- Echtzeit-Texterkennung von Dialogboxen und Untertiteln in Spielen, Emulatoren und Visual Novels via Tesseract OCR und Windows Media OCR Engine.
- Anpassbares transparentes Click-through-Overlay ueber dem Spielfenster ohne Unterbrechung des Gameplays.
- Vollstaendig offline-faehige KI-Uebersetzung ueber lokale LLMs mit Ollama und Llama.cpp sowie Support fuer LibreTranslate, DeepL und Google Translate.
- Integrierte Spielebibliothek mit Steam-Erkennung, Dashboard, Ressourcen-Patcher und Community-Bereich.
- Schnelles Caching mit Moka, lokale SQLite-Datenbank und sichere Verschluesselung per Argon2 und AES-256.

Laden Sie Setup.exe oder Portable.zip aus den Releases herunter, starten Sie die App und waehlen Sie Erfassungsbereich sowie Uebersetzungs-Engine aus.

</div>

</details>

<details>
<summary><strong>English</strong></summary>

<div>

**Intelligent AI-powered OCR and real-time translation suite for video games, emulators, and visual novels.**

- Real-time screen region capture and subtitle tracking for games, emulators, and visual novels powered by Tesseract OCR and Windows Media OCR Engine.
- Customizable transparent click-through overlay rendered above the game window without interrupting gameplay.
- Offline neural translation via local LLMs (Ollama API and Llama.cpp), plus LibreTranslate, DeepL API, and Google Translate Engine support.
- Unified workspace featuring Steam game library detection, project dashboard, resource patcher, and community translation sharing.
- Native Rust/Tauri backend with Tokio async runtime, SQLite persistence, Moka caching, and Argon2/AES-256 security.

Download Setup.exe or Portable.zip from Releases, launch the app, select your screen capture region, and pick a translation engine.

</div>

</details>

<details>
<summary><strong>Español</strong></summary>

<div>

**Sistema inteligente de OCR y traduccion con IA en tiempo real para videojuegos, emuladores y novelas visuales.**

- Captura de pantalla por zonas y seguimiento de subtitulos en tiempo real para juegos, emuladores y novelas visuales con Tesseract OCR y Windows Media OCR Engine.
- Superposicion transparente interactiva (click-through) sobre el juego sin interrumpir la partida.
- Traduccion neuronal sin conexion mediante modelos locales con Ollama y Llama.cpp, ademas de LibreTranslate, DeepL y Google Translate.
- Biblioteca de juegos con deteccion de Steam, panel de control, modulo de parcheo de recursos y seccion de comunidad.
- Backend nativo en Rust y Tauri con SQLite, cache Moka y cifrado Argon2 y AES-256.

Descarga Setup.exe o Portable.zip desde Releases, inicia la aplicacion y configura la zona de captura y el motor de traduccion.

</div>

</details>

<details>
<summary><strong>Français</strong></summary>

<div>

**Systeme intelligent d'OCR et de traduction par IA en temps reel pour jeux video, emulateurs et visual novels.**

- Capture de zones d'ecran et suivi des sous-titres en temps reel dans les jeux, emulateurs et visual novels via Tesseract OCR et Windows Media OCR Engine.
- Affichage des traductions dans une superposition transparente interactive (click-through) par-dessus le jeu sans couper la partie.
- Traduction neuronale hors ligne avec les modeles locaux Ollama et Llama.cpp, ainsi que LibreTranslate, DeepL et Google Translate.
- Bibliotheque de jeux avec detection Steam, tableau de bord, outil de patch des ressources et espace communautaire.
- Backend natif Rust et Tauri avec SQLite, cache Moka et chiffrement Argon2 et AES-256.

Telechargez Setup.exe ou Portable.zip depuis Releases, lancez l'application puis configurez la zone de capture et le moteur de traduction.

</div>

</details>

<details>
<summary><strong>Italiano</strong></summary>

<div>

**Sistema intelligente di OCR e traduzione IA in tempo reale per videogiochi, emulatori e visual novel.**

- Cattura dello schermo a zone e rilevamento dei sottotitoli in tempo reale per giochi, emulatori e visual novel con Tesseract OCR e Windows Media OCR Engine.
- Overlay trasparente click-through sopra la finestra di gioco senza interrompere la sessione.
- Traduzione neurale offline tramite modelli locali con Ollama e Llama.cpp, oltre a LibreTranslate, DeepL e Google Translate.
- Libreria giochi con rilevamento Steam, dashboard di gestione, modulo patcher per le risorse e sezione community.
- Backend nativo in Rust e Tauri con database SQLite, cache Moka e cifratura Argon2 e AES-256.

Scarica Setup.exe o Portable.zip da Releases, avvia l'app e imposta l'area di cattura e il motore di traduzione.

</div>

</details>

<details>
<summary><strong>Português (Brasil)</strong></summary>

<div>

**Sistema inteligente de OCR e traducao com IA em tempo real para videogames, emuladores e visual novels.**

- Captura de area da tela e reconhecimento de dialogos e legendas em tempo real em jogos, emuladores e visual novels com Tesseract OCR e Windows Media OCR Engine.
- Sobreposicao transparente click-through acima da janela do jogo sem interromper a jogabilidade.
- Traducao neural offline com modelos locais via Ollama e Llama.cpp, alem de suporte a LibreTranslate, DeepL e Google Translate.
- Biblioteca de jogos com deteccao Steam, painel de controle, modulo de patch de recursos e area da comunidade.
- Backend nativo em Rust e Tauri com SQLite, cache Moka e criptografia Argon2 e AES-256.

Baixe Setup.exe ou Portable.zip na secao Releases, abra o aplicativo e selecione a area de captura e o motor de traducao.

</div>

</details>

<details>
<summary><strong>Tiếng Việt</strong></summary>

<div>

**He thong OCR va dich game, trinh gia lap, visual novel theo thoi gian thuc bang AI cuc bo.**

- Chup vung man hinh va nhan dien hoi thoai, phu de theo thoi gian thuc trong game, trinh gia lap va visual novel qua Tesseract OCR va Windows Media OCR Engine.
- Hien thi ban dich qua lop phu trong suot xuyen thao tac (click-through) ngay tren cua so game ma khong gian doan trai nghiem.
- Dich ngoai tuyen bang mo hinh ngon ngu cuc bo qua Ollama va Llama.cpp, ho tro them LibreTranslate, DeepL va Google Translate.
- Tich hop thu vien game nhan dien Steam, bang dieu khien, cong cu patch tai nguyen va muc chia se cong dong.
- Backend Rust va Tauri hieu nang cao voi SQLite, bo nho dem Moka va bao mat Argon2, AES-256.

Tai Setup.exe hoac Portable.zip tu muc Releases, khoi chay ung dung va chon vung chup man hinh cung bo dich mong muon.

</div>

</details>

<details>
<summary><strong>Беларуская</strong></summary>

<div>

**Інтэлектуальная сістэма распазнавання тэксту (OCR) і перакладу відэагульняў, эмулятараў і візуальных навел у рэальным часе і на ўзроўні рэсурсаў.**

- Захоп дыялогавых вокнаў і субтытраў у гульнях, эмулятарах і візуальных навелах праз Tesseract OCR і Windows Media OCR Engine.
- Празрысты аверлэй паверх акна гульні без перапынення геймплэю і страты фокусу.
- Аўтаномны пераклад праз лакальныя нейрасеткі Ollama і Llama.cpp, а таксама падтрымка LibreTranslate, DeepL і Google Translate.
- Бібліятэка гульняў з пошукам Steam, панэль кіравання, модуль патчынгу рэсурсаў і раздзел супольнасці.
- Хуткае кэшаванне ў аператыўнай памяці (Moka), база даных SQLite і шыфраванне ключаў з дапамогай Argon2 і AES-256.

Спампуйце інсталятар Setup.exe або архіў Portable.zip з Releases, запусціце праграму і абярыце вобласць захопу ды рухавік перакладу.

</div>

</details>

<details>
<summary><strong>Русский</strong></summary>

<div>

**Интеллектуальная система экранного OCR и AI-перевода видеоигр, эмуляторов и визуальных новелл в реальном времени.**

- Экранный захват диалоговых окон и субтитров в играх, эмуляторах и визуальных новеллах с помощью Tesseract OCR и Windows Media OCR Engine.
- Прозрачный настраиваемый click-through оверлей поверх окна игры без перехвата управления.
- Автономный перевод локальными нейросетями через Ollama и Llama.cpp, а также поддержка LibreTranslate, DeepL и Google Translate.
- Библиотека игр с обнаружением Steam, панель управления, модуль патчинга ресурсов и раздел сообщества.
- Нативный бэкенд на Rust и Tauri с базой SQLite, кэшем Moka и шифрованием Argon2 и AES-256.

Скачайте Setup.exe или Portable.zip из раздела Releases, запустите приложение и укажите зону захвата экрана и движок перевода.

</div>

</details>

<details>
<summary><strong>Українська</strong></summary>

<div>

**Інтелектуальна система екранного OCR та AI-перекладу відеоігор, емуляторів і візуальних новел у реальному часі.**

- Екранний захоп діалогових вікон і субтитрів в іграх, емуляторах та візуальних новелах за допомогою Tesseract OCR і Windows Media OCR Engine.
- Прозорий click-through оверлей поверх вікна гри без втрати фокусу та переривання геймплею.
- Автономний переклад локальними нейромережами через Ollama і Llama.cpp, а також підтримка LibreTranslate, DeepL і Google Translate.
- Бібліотека ігор із виявленням Steam, панель керування, модуль патчингу ресурсів і розділ спільноти.
- Нативний бекенд на Rust і Tauri з базою SQLite, кешем Moka та шифруванням Argon2 і AES-256.

Завантажте Setup.exe або Portable.zip із розділу Releases, запустіть програму та оберіть область захоплення й рушій перекладу.

</div>

</details>

<details>
<summary><strong>اردو</strong></summary>

<div dir="rtl">

**ویڈیو گیمز، ایمولیٹرز اور ویژول ناولز کے لیے رئیل ٹائم OCR اور مقامی AI ترجمہ نظام۔**

- Tesseract OCR اور Windows Media OCR Engine کے ذریعے گیمز، ایمولیٹرز اور ویژول ناولز کے مکالموں اور سب ٹائٹلز کی فوری اسکرین کیپچرنگ۔
- گیم پلے میں خلل ڈالے بغیر گیم ونڈو کے اوپر حسب ضرورت شفاف کلک تھرو اوورلے میں ترجمے کی نمائش۔
- Ollama اور Llama.cpp کے ذریعے مکمل طور پر آف لائن مقامی LLM ترجمہ، نیز LibreTranslate، DeepL اور Google Translate کی سہولت۔
- Steam گیم ڈیٹیکشن لائبریری، ڈیش بورڈ، ریسورس پیچر اور کمیونٹی شیئرنگ کے ساتھ مکمل ورک اسپیس۔
- SQLite، Moka کیشنگ اور Argon2 و AES-256 سیکیورٹی کے ساتھ تیز Rust اور Tauri بیک اینڈ۔

Releases سے Setup.exe یا Portable.zip ڈاؤن لوڈ کریں، ایپ چلائیں اور اسکرین کیپچر ایریا اور ترجمہ انجن منتخب کریں۔

</div>

</details>

<details>
<summary><strong>العربية</strong></summary>

<div dir="rtl">

**نظام ذكي للتعرف الضوئي وترجمة ألعاب الفيديو والمحاكيات والروايات المرئية في الوقت الفعلي عبر نماذج الذكاء الاصطناعي المحلية.**

- التقاط فوري لمناطق الحوار والترجمة النصية من الألعاب والمحاكيات والروايات المرئية عبر Tesseract OCR ومحرك Windows Media OCR.
- عرض الترجمة داخل طبقة شفافة فوق نافذة اللعبة دون مقاطعة اللعب أو سرقة التركيز.
- دعم الترجمة المحلية دون إنترنت عبر نماذج Ollama وLlama.cpp إلى جانب LibreTranslate وDeepL وGoogle Translate.
- مكتبة ألعاب متكاملة مع اكتشاف Steam، ولوحة تحكم، وأداة تعديل الملفات، ومساحة للمجتمع.
- تخزين محلي سريع عبر SQLite وMoka مع حماية المفاتيح باستخدام Argon2 وAES-256.

قم بتنزيل ملف Setup.exe أو الأرشيف المحمول Portable.zip من قسم Releases، ثم شغّل التطبيق وحدد منطقة الالتقاط ومحرك الترجمة المطلوب.

</div>

</details>

<details>
<summary><strong>हिन्दी</strong></summary>

<div>

**वीडियो गेम्स, एमुलेटर और विजुअल नॉवेल्स के लिए रियल-टाइम OCR और लोकल AI अनुवाद प्रणाली।**

- Tesseract OCR और Windows Media OCR Engine के साथ गेम्स, एमुलेटर और विजुअल नॉवेल्स के डायलॉग व सबटाइटल का रियल-टाइम स्क्रीन कैप्चर।
- गेमप्ले को रोके बिना गेम विंडो के ऊपर कस्टमाइजेबल पारदर्शी क्लिक-थ्रू ओवरले में अनुवाद प्रदर्शन।
- Ollama और Llama.cpp के जरिए पूरी तरह ऑफलाइन लोकल LLM अनुवाद, साथ ही LibreTranslate, DeepL और Google Translate का सपोर्ट।
- Steam गेम डिटेक्शन, प्रोजेक्ट डैशबोर्ड, रिसोर्स पैचर और कम्युनिटी शेयरिंग के साथ एकीकृत वर्कस्पेस।
- Tokio, SQLite, Moka कैशिंग और Argon2 व AES-256 सुरक्षा के साथ तेज Rust और Tauri बैकएंड।

Releases से Setup.exe या Portable.zip डाउनलोड करें, ऐप चलाएं और स्क्रीन कैप्चर क्षेत्र तथा अनुवाद इंजन चुनें।

</div>

</details>

<details>
<summary><strong>বাংলা</strong></summary>

<div>

**গেম, এমুলেটর ও ভিজ্যুয়াল নভেলের জন্য রিয়েল-টাইম OCR এবং স্থানীয় AI ভিত্তিক বুদ্ধিমান অনুবাদ ব্যবস্থা।**

- Tesseract OCR এবং Windows Media OCR Engine ব্যবহার করে গেম, এমুলেটর ও ভিজ্যুয়াল নভেলের সংলাপ ও সাবটাইটেল তাৎক্ষণিকভাবে শনাক্ত করা।
- গেমপ্লে বাধাগ্রস্ত না করেই গেমের ওপর কাস্টমাইজযোগ্য স্বচ্ছ ক্লিক-থ্রু ওভারলেতে অনুবাদ প্রদর্শন।
- Ollama ও Llama.cpp দিয়ে সম্পূর্ণ অফলাইন AI অনুবাদ, পাশাপাশি LibreTranslate, DeepL এবং Google Translate সহায়তা।
- Steam গেম ডিটেকশন, ড্যাশবোর্ড, রিসোর্স প্যাচার এবং কমিউনিটি শেয়ারিংসহ পূর্ণাঙ্গ ওয়ার্কস্পেস।
- SQLite ডেটাবেজ, Moka ক্যাশিং এবং Argon2 ও AES-256 এনক্রিপশনের মাধ্যমে নিরাপদ ও দ্রুত কর্মক্ষমতা।

Releases থেকে Setup.exe ইনস্টলার বা Portable.zip আর্কাইভ ডাউনলোড করে চালু করুন, এরপর স্ক্রিন ক্যাপচার এলাকা ও অনুবাদ ইঞ্জিন নির্বাচন করুন।

</div>

</details>

<details>
<summary><strong>日本語</strong></summary>

<div>

**ビデオゲーム、エミュレータ、ビジュアルノベル向けのリアルタイムOCRおよびローカルAI翻訳システム。**

- Tesseract OCRとWindows Media OCR Engineによるゲーム、エミュレータ、ビジュアルノベルの会話ウィンドウや字幕のリアルタイム認識。
- ゲームプレイを妨げない透明クリックスルーオーバーレイでの翻訳テキスト表示。
- OllamaとLlama.cppを用いた完全オフラインのローカルLLM翻訳に加え、LibreTranslate、DeepL、Google Translateに対応。
- Steamゲーム自動検出対応ライブラリ、ダッシュボード、リソースパッチャー、コミュニティ共有機能を統合。
- RustとTauriによるネイティブバックエンド、SQLite永続化、Mokaキャッシュ、Argon2とAES-256によるデータ保護を搭載。

ReleasesからSetup.exeまたはPortable.zipをダウンロードして起動し、画面キャプチャ範囲と翻訳エンジンを設定してください。

</div>

</details>

<details>
<summary><strong>简体中文</strong></summary>

<div>

**面向视频游戏、模拟器与视觉小说的实时 OCR 识别及本地 AI 翻译系统。**

- 借助 Tesseract OCR 与 Windows Media OCR Engine 实时捕获并识别游戏、模拟器与视觉小说中的对话窗口及字幕。
- 通过可定制的透明点击穿透浮层在游戏画面上方直接显示译文，不打断正常游玩。
- 支持通过 Ollama 与 Llama.cpp 运行本地大语言模型进行完全离线翻译，同时兼容 LibreTranslate、DeepL 与 Google Translate。
- 集成支持 Steam 检测的游戏库、控制台面板、资源补丁模块以及社区翻译分享空间。
- 基于 Rust 与 Tauri 原生后端构建，结合 SQLite 持久化、Moka 缓存与 Argon2、AES-256 加密保护。

从 Releases 下载 Setup.exe 或 Portable.zip，启动程序后框选屏幕识别区域并选择翻译引擎即可使用。

</div>

</details>
