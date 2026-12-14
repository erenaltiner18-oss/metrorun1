APK almak icin:
1) github.com'da yeni (bos) bir repo olustur.
2) Bu klasorun icindekileri (.github dahil) repoya yukle.
3) Actions sekmesi > "Build APK" calisir (~3-5 dk) > Artifacts > MetroRun-apk.
4) Inen zip'ten app-debug.apk'yi telefona kur (bilinmeyen kaynaklara izin ver).
Not: Ekran yonu portrait kilitli; yatay istersen build.yml'de "portrait" -> "landscape" yap.
