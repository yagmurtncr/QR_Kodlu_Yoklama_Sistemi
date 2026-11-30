# 🎓 Smart QR: paylaşılamayan bir QR kodla saniyeler içinde ders yoklaması

[![Kotlin](https://img.shields.io/badge/Language-Kotlin-orange.svg)](https://kotlinlang.org)
[![Android](https://img.shields.io/badge/Platform-Android-green.svg)](https://developer.android.com)
[![Firebase](https://img.shields.io/badge/Backend-Firebase-yellow.svg)](https://firebase.google.com)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Geleneksel yoklama yöntemlerindeki zaman kaybını ve sahteciliği (arkadaşı yerine imza atma) ortadan kaldıran
**bulut tabanlı, gerçek zamanlı ve yüksek güvenlikli** bir mobil eğitim yönetimi platformu.

[English](README.md) · **Türkçe**

## Bu nedir?

İsim okumak ya da imza kâğıdı dolaştırmak dersten zaman çalar; üstelik olmayan bir arkadaş yerine imza atmak çok kolaydır. Smart QR ile öğretmen bir QR kod gösterir, öğrenciler telefonlarıyla okutur ve yoklama tamamlanır. Kod her 20 saniyede değişir ve yalnızca öğretmenin 100 m yakınında çalışır; bu yüzden evdeki bir arkadaşa gönderilen fotoğraf işe yaramaz.

- **Öğretmenler için:** dersi tek dokunuşla başlatın, QR'ı tahtaya yansıtın, ders sonunda PDF ya da Excel liste alın.
- **Öğrenciler için:** okutun ve geçin; kendi devam istatistiklerinizi istediğiniz an görün.
- **Yöneticiler için:** dersleri tanımlayın ve öğretmen atamalarını aynı uygulamadan yapın.

![Saniyeler içinde yoklama, arkadaş yerine imza yok](docs/images/how_it_works_tr.svg)

---

## 🚀 Öne Çıkan Özellikler

### 🛡️ Güvenlik ve Yenilik
*   **Dinamik token:** QR kod sabit değildir; `UUID` ile her 20 saniyede yenilenir, bu yüzden fotoğrafını çekip paylaşmak işe yaramaz.
*   **GPS konum sınırı:** öğrenci yalnızca öğretmenle aynı konumdayken (100 m yarıçap) yoklama verebilir.
*   **E-posta doğrulama:** e-postasını onaylamayan kullanıcılar giriş yapamaz.
*   **Web QR (projeksiyon desteği):** öğretmen QR kodu tek tıkla sınıf ekranına yansıtabilir.

### 📊 Raporlama ve Analiz
*   **Akıllı panel:** `MPAndroidChart` ile pasta ve çubuk grafiklerle devam oranlarını canlı takip edin.
*   **Resmi PDF rapor:** `iText7` motoruyla tek tıkla profesyonel bir yoklama listesi oluşturun.
*   **Excel (XLSX) dışa aktarma:** `Apache POI` ile üniversite otomasyon sistemleriyle uyumlu biçimde veri indirin.

### 🏛️ Kurumsal Hiyerarşi
*   **Yönetici:** kurumları tanımlar, ders–öğretmen atamalarını yönetir.
*   **Öğretmen:** dersi başlatır, dinamik QR'ı yönetir ve rapor alır.
*   **Öğrenci:** atandığı derslere katılır ve kişisel istatistiklerini takip eder.

---

## 🛠️ Teknolojiler

*   **Dil:** Kotlin
*   **Mimari:** MVVM, View Binding
*   **Backend:** Firebase (Auth, Firestore, Cloud Messaging)
*   **Görüntü:** Google ML Kit (Barcode Scanning) ve CameraX
*   **Analiz:** MPAndroidChart
*   **Raporlama:** iText7 (PDF) ve Apache POI (Excel)
*   **Arayüz:** Lottie animasyonları ve modern Material 3 (SaaS tarzı)

---

## 📦 Kurulum

1.  Projeyi klonlayın:
    ```bash
    git clone https://github.com/yagmurtncr/QR_Kodlu_Yoklama_Sistemi.git
    ```
2.  Firebase Console'dan `google-services.json` dosyasını indirip `app/` klasörüne kopyalayın.
3.  Projeyi Android Studio'da açın ve **Sync Gradle** çalıştırın.
4.  İzinler: uygulama ilk açılışta **Kamera** ve **Konum** izni ister.

---

## 📐 Sistem Akışı

1.  **Giriş:** kullanıcının rolü (Yönetici / Öğretmen / Öğrenci) otomatik algılanır.
2.  **Öğretmen:** ders seç → konumu kaydet → 20 saniyelik QR döngüsünü başlat.
3.  **Öğrenci:** QR'ı okut → token doğrulanır → konum (GPS) doğrulanır.
4.  **Sonuç:** veri Firestore'a yazılır ve grafikler gerçek zamanlı güncellenir.

<details>
<summary>Ayrıntılı akış</summary>

```mermaid
flowchart TD
    Auth["🔐 Giriş (Firebase Auth)"] --> Role{"Kullanıcı rolü?"}

    Role -->|Yönetici| Adm["Dersleri tanımla<br/>öğretmen ata"]
    Role -->|Öğretmen| T1["Ders seç"]
    Role -->|Öğrenci| S1["QR okut (ML Kit + CameraX)"]

    T1 --> T2["Konumu kaydet (GPS)"]
    T2 --> T3["20 sn dinamik QR başlat (UUID)"]

    S1 --> S2{"Token geçerli<br/>ve konum içinde mi?"}
    T3 -.->|token| S2
    S2 -->|evet| Mark["Yoklamayı işaretle"]
    S2 -->|hayır| Reject["Reddet"]

    Adm --> FS[("Firestore")]
    Mark --> FS
    FS --> Dash["📊 Canlı paneller<br/>(MPAndroidChart) · PDF/Excel raporlar"]
```

</details>

---

## 🌐 Web QR Sayfası

Öğretmen panelindeki **Bilgisayarda göster (Web QR)** düğmesi bir Firebase Hosting sayfası açar. Sayfa
`Lessons/{lessonId}` belgesini dinler ve `activeToken` her değiştiğinde QR kodu canlı yeniler.

### Yayınlama

1. Firebase CLI'ı kurun.
2. Proje kök dizininde giriş yapıp hosting'i başlatın:

```bash
firebase login
firebase init hosting
firebase deploy --only hosting
```

3. Yayından sonra adres şöyle görünür:

```text
https://qr-kodlu-yoklama-takip-sistemi.web.app/?lessonId=<LESSON_ID>
```

`<LESSON_ID>` yerine öğretmen ekranında görünen ders kimliğini yazın. Öğretmen bu sayfayı bir bilgisayarda
açtığında QR otomatik görünür ve her 20 saniyede yenilenir.

---

## 📧 İletişim ve Geliştirici
**Nur Yağmur Tuncer** — [GitHub](https://github.com/yagmurtncr)

---
*Bu proje, modern eğitim teknolojisinde güvenlik ile hızı birleştirmek için geliştirildi.*
