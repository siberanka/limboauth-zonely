# LimboAuth (Zonely Edition)

[English](#english) | [Türkçe](#türkçe)

---

## English

LimboAuth (Zonely Edition) is a highly optimized authentication plugin for Velocity proxies, integrating specific patches from the Zonely-LimboAuth fork. It provides a secure and seamless authentication experience using a virtual server (Limbo) environment.

### 🌟 Key Features
- **Zonely Integration**: Full compatibility with Zonely's database schema and logic.
- **Advanced Premium Logic**: Automatic Mojang/External API checks for premium accounts with auto-login support.
- **2FA (TOTP)**: Secure your accounts with Time-based One-Time Passwords (Google Authenticator, etc.).
- **Brute-Force Protection**: Automatic IP-based rate limiting and connection blocking for failed attempts.
- **Custom Database Schema**: Uses the optimized `userslist` table format instead of the standard standard LimboAuth table.
- **BCrypt Hashing**: High-security password storage with customizable cost.
- **Hybrid Support**: Works with Geyser/Floodgate, Online, and Offline mode players simultaneously.

### 🚀 Build Instructions
To build the plugin from source, ensure you have JDK 17+ installed:
```bash
./gradlew shadowJar
```
The compiled JAR will be located in `build/libs/`.

### 📂 Database Configuration
This version uses a custom table structure for integration with web scripts:
- **Table Name**: `userslist`
- **Primary Key**: `subname` (lowercase name)
- **Password Field**: `password` (BCrypt prefixed with `BCRYPT$`)

---

## Türkçe

LimboAuth (Zonely Sürümü), Velocity proxy'leri için geliştirilmiş, Zonely-LimboAuth fork'undan gelen özel yamaların entegre edildiği yüksek performanslı bir kimlik doğrulama eklentisidir. Sanal sunucu (Limbo) ortamını kullanarak oyunculara güvenli ve pürüzsüz bir giriş deneyimi sunar.

### 🌟 Temel Özellikler
- **Zonely Entegrasyonu**: Zonely'nin veri tabanı şeması ve mantığı ile tam uyumluluk.
- **Gelişmiş Premium Mantığı**: Premium hesaplar için otomatik Mojang/Harici API kontrolleri ve otomatik giriş desteği.
- **2FA (TOTP)**: Google Authenticator ve benzeri uygulamalarla hesaplarınızı çift aşamalı korumaya alın.
- **Brute-Force Koruması**: Hatalı giriş denemelerinde IP tabanlı otomatik sınırlama ve engelleme.
- **Özel Veri Tabanı Şeması**: Standart LimboAuth tablosu yerine, web scriptleri ile uyumlu optimize edilmiş `userslist` tablosunu kullanır.
- **BCrypt Şifreleme**: Özelleştirilebilir işlem maliyeti ile yüksek güvenlikli şifre saklama.
- **Hibrit Destek**: Geyser/Floodgate, Online ve Offline mod oyuncularını aynı anda destekler.

### 🚀 Kurulum ve Build
Eklentiyi kaynaktan derlemek için JDK 17+ yüklü olduğundan emin olun:
```bash
./gradlew shadowJar
```
Derlenmiş JAR dosyası `build/libs/` klasöründe yer alacaktır.

### 📂 Veri Tabanı Yapılandırması
Bu sürüm, web scriptleri ile entegrasyon için özel bir tablo yapısı kullanır:
- **Tablo İsmi**: `userslist`
- **Birincil Anahtar**: `subname` (küçük harf kullanıcı adı)
- **Şifre Sütunu**: `password` (`BCRYPT$` ön ekli BCrypt hash'i)

---

## Commands & Permissions / Komutlar ve Yetkiler

| Command / Komut | Permission / Yetki | Description / Açıklama |
| :--- | :--- | :--- |
| `/login` | - | Standard user login / Standart giriş. |
| `/register` | - | Standard user registration / Standart kayıt. |
| `/2fa` | `limboauth.commands.totp` | 2FA management / 2FA yönetimi. |
| `/premium` | `limboauth.commands.premium` | Set account as premium / Hesabı premium yapar. |
| `/changepassword` | `limboauth.commands.changepassword` | Change password / Şifre değiştirme. |
| `/forceunregister`| `limboauth.admin.forceunregister`| Admin: Unregister user / Yönetici: Kayıt silme. |
| `/lauth reload` | `limboauth.admin.reload` | Reload config / Yapılandırmayı yenile. |

---
*Maintained by the original Elytrium team & patched for Zonely compatibility.*
