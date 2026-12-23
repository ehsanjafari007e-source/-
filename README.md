from pathlib import Path
import zipfile

base = Path("/mnt/data/ShahrFarsh")
wf = base / ".github/workflows"
wf.mkdir(parents=True, exist_ok=True)
(wf / "build-apk.yml").write_text("""name: Build Shahr Farsh APK

on:
  workflow_dispatch:
  push:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout source
        uses: actions/checkout@v4

      - name: Set up Java 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: "8.7"

      - name: Build debug APK
        run: gradle :app:assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: ShahrFarsh-debug-apk
          path: app/build/outputs/apk/debug/app-debug.apk
          if-no-files-found: error
""", encoding="utf-8")
(base / "README_FA.txt").write_text("""پروژه شهر فرش: پژمان — نسخه ۰.۱

ساخت APK با GitHub Actions:
1) در GitHub یک مخزن جدید و خالی بسازید (مخزن My-Life-Garage- را تغییر ندهید).
2) فایل ZIP را باز کنید و همه محتویات پوشه ShahrFarsh را در مخزن جدید بارگذاری کنید؛ پوشه .github هم باید همراه فایل‌ها باشد.
3) در GitHub وارد زبانه Actions شوید و اجرای Build Shahr Farsh APK را بررسی کنید. با هر Push به main نیز خودکار اجرا می‌شود.
4) پس از سبز شدن اجرای workflow، وارد همان اجرای موفق شوید و از بخش Artifacts فایل ShahrFarsh-debug-apk را دانلود کنید.
5) ZIP آرتیفکت را باز کنید؛ app-debug.apk فایل نصب‌شدنی است.

نیازمندی ساخت محلی: Android Studio یا Gradle 8.7 و Java 17.
حداقل اندروید برنامه: Android 6.0 (API 23). برنامه افقی و آفلاین است.
""", encoding="utf-8")
zip_path = Path("/mnt/data/ShahrFarsh_GitHub_APK_Builder.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for f in base.rglob("*"):
        if f.is_file():
            z.write(f, f.relative_to(base.parent))
print(f"GitHub Actions builder package created: {zip_path} ({zip_path.stat().st_size} bytes)")
