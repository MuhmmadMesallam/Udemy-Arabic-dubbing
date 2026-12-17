<div align="center">

# 🇪🇬 Udemy Egyptian Dub
### دبلجة وترجمة كورسات Udemy بالعامية المصرية لحظياً

[![Python 3.11+](https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Platform Windows & macOS](https://img.shields.io/badge/Platform-Windows%20%7C%20macOS-0078D6?logo=windows&logoColor=white)](#quick-start)
[![Chrome Extension MV3](https://img.shields.io/badge/Extension-Manifest%20V3-4285F4?logo=googlechrome&logoColor=white)](#chrome--edge-extension-setup)
[![CI](https://github.com/OWNER/REPO/actions/workflows/ci.yml/badge.svg)](#development--testing)
[![License: MIT](https://img.shields.io/badge/License-MIT-22C55E.svg)](LICENSE)

**تطبيق سطح مكتب + خادم محلي FastAPI + إضافة Chrome/Edge** لترجمة ودبلجة محاضرات Udemy بالعامية المصرية أو العربية الفصحى، مع مزامنة تلقائية ذكية مع مشغل الفيديو على **Windows** و**macOS**.

</div>

---

## ✨ أبرز الإمكانيات (Key Features)

### 1) وضعان منفصلان داخل البرنامج وإضافة المتصفح
| الوضع | الوصف | صوت المحاضر الأصلي |
|---|---|---|
| **ترجمة فقط (`Subtitle-Only`)** | ترجمة نصية احترافية متزامنة تظهر فوق فيديو Udemy مباشرة | يعمل بالسرعة والمستوى الطبيعي بدون كتم أو تبطيء |
| **دبلجة كاملة (`Dubbing`)** | ترجمة سياقية كاملة للمحاضرة مع توليد نطق مصري متزامن وضبط سرعة التشغيل | كتم أو خفض تلقائي (`0%` – `25%`) + تبطيء `0.5x` / إيقاف مؤقت للجمل الطويلة |

### 2) محركات القراءة والنطق (`TTS Backends`)
| المحرك | النوع | اللغة واللهجة | ملاحظات |
|---|---|---|---|
| **`tiny_voca_egy_f` / `tiny_voca_egy_m`** | أوفلاين (عصبي خفيف) | مصري (`سلمى` / `طارق`) + إنجليزي | يعتمد على `oddadmix/tiny-voca-neural-egyptian-code-switching` + قاموس قاهري 49,899 كلمة؛ يُحمّل بضغطة زر من داخل البرنامج في `.venv-nabra` |
| **`windows_reader`** | أوفلاين (مدمج في ويندوز) | مصري (`Microsoft Hoda ar-EG`) | يعمل فوراً على Windows 10/11 بدون أي تحميلات إضافية |
| **`edge`** | أونلاين (مجاني بدون مفتاح) | مصري (`ar-EG-ShakirNeural` وغيره) | بديل سريع وموثوق على Windows وmacOS |
| **`namaa_cloud`** / **`google_tts`** / **`gemini`** | أونلاين | عربي / مصري | خيارات إضافية للنسخ الاحتياطي أو الأصوات السحابية |

### 3) 11 مزود ترجمة + 3 أساليب إخراج
- **سحابي / مجاني بمفتاح:** `Gemini` (`gemini-3-flash-preview`)، `Groq`، `OpenRouter (:free)`، `Mistral`، `DeepL Free`، `Bing / Microsoft Translator`، أو أي endpoint متوافق مع `OpenAI API` (مثل Cerebras / DeepSeek / GitHub Models).
- **مجاني بدون مفتاح:** `Google Translate`، `MyMemory`.
- **محلي أوفلاين 100%:** `Ollama` (`gemma3:12b`) و`LM Studio`.
- **أساليب الترجمة (`TRANSLATION_STYLE`):**
  1. `egyptian_plain`: عامية مصرية بدون تشكيل مع إبقاء المصطلحات التقنية بالإنجليزية.
  2. `egyptian_tashkeel`: عامية مصرية بالتشكيل لضبط مخارج النطق في القارئ الصوتي.
  3. `arabic_english_terms`: عربية فصحى واضحة مع إبقاء المصطلحات التقنية بالإنجليزية.

### 4) مزامنة وتحكم احترافي داخل المتصفح
- التهام السريع لملفات الترجمة (`.vtt`) مباشرة من مشغل Udemy وترتيب أولوية المعالجة بدءاً من توقيت المشاهدة الحالي.
- تعويض الجمل الأطول من وقتها الأصلي عبر **تبطيء الفيديو التدريجي (`VIDEO_SLOWDOWN_RATE=0.5`)** ثم الإيقاف المؤقت التلقائي فقط عند الحاجة.
- إزاحة توقيت مرنة للصوت والترجمة (`-1.0s` إلى `+1.0s`).
- واجهة سطح مكتب مبنية بـ `pywebview` لإدارة الإعدادات ومفاتيح API وتشغيل/إيقاف الخادم (`127.0.0.1:8765`) وتحميل الموديلات الأوفلاين.

---

## 🏗️ آلية العمل (Architecture)

```mermaid
flowchart LR
    A[Udemy Video Player] -->|VTT Captions & Timestamp| B[Chrome Extension MV3]
    B -->|HTTP JSON| C[FastAPI Server :8765]
    C -->|Full Context Translation| D[LLM / Translator Providers]
    C -->|Dubbing Mode| E[TTS Engine: Tiny-Voca / Windows Hoda / Edge / Gemini]
    E -->|FFmpeg Duration + Sync Plan| B
    B -->|Playback Slowdown + Audio Overlay / Subtitles| A
```

---

## 📦 التحميل المباشر لويندوز (Ready-to-Run Release)

للمستخدمين على **Windows 10/11 (x64)** بدون الحاجة لتثبيت Python يدوياً:
1. حمّل ملف **`windows version.zip`** من صفحة [**Releases**](../../releases).
2. فك الضغط ثم شغّل **`UdemyEgyptianDub.exe`** مباشرة (جميع وحدات البرنامج مجمعة في `bin/udemy_dub.bin` ومرفق معها `ffmpeg` و`ffprobe` و`uv`).
3. فعّل إضافة المتصفح من مجلد `extension/` المرفق بجانب ملف التشغيل (راجع خطوات الإضافة بالأسفل).
4. للتشغيل الصوتي الأوفلاين: استخدم **`قارئ ويندوز (Hoda)`** فوراً، أو حمّل **`Tiny-Voca Neural المصري`** بضغطة زر من تبويب **تحميل الموديلات الأوفلاين** داخل التطبيق.

---

## 🚀 التشغيل من الكود المصدري (Quick Start)

### المتطلبات الأساسية
- **Python 3.11 أو 3.12+** (أو أداة [`uv`](https://docs.astral.sh/uv/)).
- **FFmpeg (`ffmpeg` و`ffprobe`)** في `PATH` أو داخل مجلد `bin/`.
- **Google Chrome** أو **Microsoft Edge**.

### Windows 10 / 11

```bat
git clone https://github.com/OWNER/REPO.git
cd REPO
setup.bat
```

خيارات `setup.bat`:
- `setup.bat --quick`: تثبيت سريع غير تفاعلي للبيئة الأساسية (`.venv` والاعتماديات و`.env`).
- `setup.bat --with-offline-tts`: تجهيز القارئ المصري الأوفلاين **Tiny-Voca** في `.venv-nabra`.
- `setup.bat --with-ollama`: تثبيت `Ollama` وسحب موديل `gemma3:12b`.
- `setup.bat --start`: تشغيل واجهة البرنامج تلقائياً بعد انتهاء التثبيت.

للتشغيل في أي وقت اضغط مرتين على **`Udemy Egyptian Dub.bat`** أو نفّذ:
```bat
start.bat          :: واجهة سطح المكتب (GUI)
start.bat --cli    :: وضع السيرفر في التيرمنال فقط
```

### macOS (Apple Silicon & Intel)

```bash
git clone https://github.com/OWNER/REPO.git
cd REPO
chmod +x setup.sh start.sh "Udemy Egyptian Dub.command"
./setup.sh
```

خيارات `setup.sh`: `--quick`، `--with-offline-tts`، `--with-ollama`، `--start`.

للتشغيل في أي وقت افتح **`Udemy Egyptian Dub.command`** أو نفّذ:
```bash
./start.sh         # واجهة سطح المكتب (GUI)
./start.sh --cli   # وضع السيرفر في التيرمنال فقط
```

---

## 🧩 تثبيت إضافة المتصفح (Chrome / Edge Extension)

1. افتح المتصفح وانتقل إلى `chrome://extensions` (أو `edge://extensions`).
2. فعّل **Developer mode** من أعلى اليمين.
3. اضغط **Load unpacked** واختر مجلد [`extension/`](extension).
4. تأكد أن الخادم المحلي يعمل (`شغال الآن` في واجهة البرنامج)، ثم افتح أي محاضرة على Udemy وتأكد من تفعيل الترجمة الإنجليزية (CC) في المشغل واضغط تشغيل من الإضافة.

---

## 🛠️ بناء حزمة ويندوز المستقلة (`.exe` + `.bin`)

لتوليد مجلد تشغيل محمول لويندوز (`UdemyEgyptianDub.exe` + الكود المترجم في `bin/udemy_dub.bin` باستخدام CPython القياسي بدون تحذيرات PyInstaller الكاذبة):

```bat
.venv\Scripts\python.exe packaging\windows\build_bin_bundle.py --output "windows version" --clean-env --clean-runtime --zip
```

- ضع `ffmpeg.exe` و`ffprobe.exe` في `bin/` و`uv.exe` في `tools/` ليتم دمجها تلقائياً داخل الحزمة.
- الخيارات `--clean-env --clean-runtime --zip` تنظف أي مفاتيح `.env` شخصية أو بيئات ثقيلة وتنتج أرشيف `windows version.zip` (~112 MB) جاهز للنشر في **GitHub Releases**.

---

## ⚙️ إعدادات `.env` الرئيسية

انسخ [`.env.example`](.env.example) إلى `.env` وأضف المفاتيح التي تريد استخدامها (ملف `.env` مستبعد تلقائياً في `.gitignore` ولا يُرفع إلى Git أبداً):

| المتغير | القيمة الافتراضية | الوصف |
|---|---|---|
| `TRANSLATOR_PROVIDER` | `gemini` | `gemini` \| `groq` \| `openrouter` \| `mistral` \| `google_translate` \| `mymemory` \| `deepl` \| `bing` \| `openai_compat` \| `ollama` \| `lmstudio` \| `sample` |
| `TRANSLATION_STYLE` | `egyptian_tashkeel` | `egyptian_plain` \| `egyptian_tashkeel` \| `arabic_english_terms` |
| `TTS_PROVIDER` | `windows_reader` | `windows_reader` \| `tiny_voca_egy_f` \| `tiny_voca_egy_m` \| `edge` \| `gemini` \| `namaa_cloud` \| `google_tts` \| `subtitle_only` |
| `TTS_SPEECH_RATE` | `1.25` | مضاعف سرعة قراءة الصوت |
| `SYNC_STRATEGY` | `slowdown` | `slowdown` (تبطيء الفيديو ثم إيقاف مؤقت) أو `pause` |
| `VIDEO_SLOWDOWN_RATE` | `0.5` | أقل سرعة لتبطيء الفيديو عند إطالة الجملة عن مدتها |
| `SERVER_PORT` | `8765` | منفذ السيرفر المحلي |

---

## 📁 هيكل المشروع (Project Structure)

```text
├── .github/workflows/ci.yml   # اختبارات تلقائية على Windows & macOS
├── extension/                 # إضافة Chrome/Edge (Manifest V3)
├── packaging/windows/         # سكربتات بناء نسخة ويندوز المستقلة (.exe + .bin)
├── samples/                   # ملفات ترجمة تجريبية (.vtt / .json)
├── scripts/                   # نقاط التشغيل (GUI / CLI / التجارب)
├── src/udemy_dub/             # الكود الأساسي (FastAPI، المترجمين، TTS، المزامنة، الواجهة)
├── tests/                     # اختبارات الوحدة والتكامل (pytest)
├── setup.bat / start.bat      # التثبيت والتشغيل على Windows
├── setup.sh / start.sh        # التثبيت والتشغيل على macOS
├── .env.example               # قالب الإعدادات الآمن
├── .gitignore                 # استبعاد الأسرار والبيئات وملفات البناء
└── LICENSE                    # رخصة MIT
```

---

## 🧪 الاختبارات والتطوير (Development & Testing)

```bash
pip install -e ".[dev]"
pytest -v
```

اختبار سريع من سطر الأوامر بدون اتصال بمترجم خارجي:

```bash
python scripts/run_experiment.py --provider sample --tts-provider edge
```

---

## 🔐 الأمان والخصوصية (Security)

- احتفظ بجميع مفاتيح API داخل `.env` المحلي فقط (ملف [`.gitignore`](.gitignore) يمنع رفع `.env` و`.env.*` ومجلدات البيئات و`windows version/` وملفات `.exe/.bin/.zip`).
- راجع `git status` دائماً قبل الـ Commit والـ Push للتأكد من خلوها من أي بيانات خاصة.

## 📄 الترخيص (License)

هذا المشروع مرخّص بموجب رخصة [**MIT License**](LICENSE).
