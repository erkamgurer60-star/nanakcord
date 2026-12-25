# Nanakcord 🌸

Kız arkadaşınla ve sevdiklerinle ortak kullanabileceğin; kalp, sakura çiçekleri ve tatlı detaylarla süslenmiş hafif, düşük pingli **Node.js + SQLite + WebRTC + Tauri v2 (Rust)** sesli/yazılı sohbet, ekran paylaşımı ve senkron müzik uygulaması.

## Öne Çıkanlar
- **Tatlı Sakura & Gece Çiçeği Temaları:** Kalp/çiçek detaylı pastel pembe-krem varsayılan arayüz ve üst çubuktan tek tıkla geçilebilen yumuşak koyu **Gece Çiçeği** modu (`🌙 / 🌸`).
- **Hızlı Tatlı Tepkiler:** Sohbet çubuğundan tek tıkla `💖 🌸 🎀 🥺 ✨` gönderme.
- **Korunan Ses & Video Kalitesi:** `AudioWorklet` tabanlı cızırtısız ses motoru (VAD, PTT, gürültü azaltma, kişi bazlı %0–200 ses), P2P WebRTC ve 1080p 60 FPS ekran paylaşımı.
- **Hafif Rust + Tauri v2 Masaüstü:** Windows DPAPI şifreli tek seferlik oturum, `nanakcord://` özel davet protokolü, sistem tepsisi ve bellek kırpma.

## 1. Sunucuyu 7/24 Ücretsiz Yayınlama (GitHub + Render Free)
1. Bu klasördeki tüm dosyaları kendi **GitHub** repona yükle.
2. [Render.com](https://render.com) üzerinde **New → Web Service** seç ve GitHub reponu bağla.
3. Ayarlar:
   - **Runtime:** Node (Node 22+ otomatik kullanılır; gerekirse Environment Variables içine `NODE_VERSION=22.14.0` ekle)
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Instance Type:** Free
4. Yayın açılınca oluşan adresi (ör. `https://nanakcord.onrender.com`) `public/js/app.js` içindeki `DEFAULT_CLOUD_SERVER` satırına yazıp GitHub'a tekrar push et.

## 2. Windows `.exe` ve `.zip` Paketini Alma
- **Otomatik (GitHub Actions — önerilen):** Kodu GitHub'a yüklediğinde **Actions → Build Nanakcord Windows** otomatik çalışır. İş bitince **Artifacts** altından `Nanakcord.exe` ve `Nanakcord-Windows.zip` dosyasını indirip doğrudan paylaşabilirsin.
- **Yerel Windows PC'de:** Rust + Visual Studio C++ Build Tools kuruluysa `src-tauri/` klasöründe `cargo build --release` çalıştır.
