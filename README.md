[README.md](https://github.com/user-attachments/files/35933030/README.md)
# EROS — Cinematic Artist Website

## Dosyalar
- `index.html`: Tek sayfalı, responsive sanatçı sitesi.
- `assets/eros-logo.png`: Orijinal logo.
- `assets/eros-portrait.jpg`: Orijinal portre.
- `assets/eros-profile.jpg`: Orijinal profil fotoğrafı (yedek).

## GitHub Pages'e yükleme
1. ZIP'i açın.
2. İçindeki `index.html` ve `assets` klasörünü GitHub deposunun ana dizinine yükleyin.
3. Değişiklikleri commit edin. GitHub Pages birkaç dakika içinde siteyi günceller.

## Gerçek müzik dosyasını ekleme
Geçen Zamana'nın MP3 dosyasını `assets/gecen-zamana.mp3` adıyla `assets` klasörüne ekleyin.
Player, ilerleme çubuğu, ses kontrolü ve Web Audio API görselleştiricisi bu dosyayla çalışır.
Dosya henüz pakette yoktur; mevcut kaynak ZIP'inde gerçek ses dosyası bulunmuyordu.

## Notlar
- Spotify sanatçı bağlantısı ve e-posta, sağlanan mevcut siteden korundu.
- Instagram ve YouTube adresleri kaynakta boş bağlantı olduğu için yeni sürüme eklenmedi.
- Kapak görseli, mevcut kaynakta ayrı bir yayın kapağı bulunmadığından geçici tipografik tasarım olarak hazırlandı.


## Bu güncellemede
- `assets/gecen-zamana-kapak.webp`: Kullanıcının sağladığı orijinal kapak görseli.
- Açılış ekranında önceki portre arka planı kaldırıldı; yeni kapak görseli kullanıldı.
- Geçen Zamana yayın kartında da aynı kapak görseli gösteriliyor.
- Sanatçı biyografisi kullanıcının gönderdiği güncel metinle değiştirildi.
- `https://d.hlmuzik.com/eros` yayın listesi sayfaya iframe olarak gömüldü.

### Liste gömme notu
Harici müzik sayfası iframe kullanımını engelliyorsa (ör. X-Frame-Options veya CSP), liste bu bölümde görünmeyebilir. Bu durumda alttaki “Eros yayın listesini ayrı pencerede aç” bağlantısı çalışmaya devam eder. Harici sayfaya erişim bu hazırlık sırasında web görüntüleyicisi tarafından doğrulanamadı.
