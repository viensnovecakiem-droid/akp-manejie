# Vārdadienas — Android lietotne un logrīks

Pilns Android projekts ar 366 dienu latviešu vārdadienu kalendāru un sākuma ekrāna logrīku (šodienas vārdi lielā fontā, rītdienas vārdi mazākā fontā).

## Kā iegūt gatavu .apk failu BEZ Android Studio (GitHub Actions)
1. Izveido jaunu bezmaksas repozitoriju vietnē https://github.com/new
2. Augšupielādē visus šīs mapes failus (ieskaitot `.github/workflows/build-apk.yml`).
3. Atver cilni **Actions** → izvēlies **Build Android APK** (pēc ~1 minūtes būs gatavs).
4. Apakšā sadaļā **Artifacts** lejupielādē **Vardadienas-Android-APK** (`app-debug.apk`), pārsūti uz savu Android tālruni un uzinstalē!

## Kā iegūt .apk ar Android Studio
1. Atver šo mapi programmā **Android Studio**.
2. Izvēlnē nospied **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
3. Gatavais fails atradīsies mapē `app/build/outputs/apk/debug/app-debug.apk`.
