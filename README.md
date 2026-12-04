# Kuş Yuvası · Değişiklik Defteri (11.2)

BT3051 Bilişim Güvenliği — 11.2 **Sürüm Kontrolü ve Değişiklik Yönetimi** için basit bir alıştırma.
Her öğrenci `mesajlar.js` dosyasına kendi satırını ekleyip GitHub'a **commit** atar. Sonra
sunumda `git log` ve `git blame` ile kimin ne zaman, neyi değiştirdiğini birlikte inceleriz.

## Öğrenci ne yapacak? (git kurmaya gerek yok, sadece tarayıcı)

1. GitHub'da bu deponun sayfasında **`mesajlar.js`** dosyasına tıkla.
2. Sağ üstteki **kalem (Edit this file)** simgesine bas.
3. `--- Yeni satırlarınızı buraya ekleyin ---` çizgisinin **altına** kendi satırını yaz:
   ```js
   { no: "ÖĞRENCİ-NO", ad: "Ad Soyad", mesaj: "kısa bir not" },
   ```
   (Satır sonundaki **virgülü silme**.)
4. Sayfanın altında **Commit changes**'e bas. Commit mesajına kendi adını yaz
   (örn. `Ali Yılmaz 123 deftere eklendi`). **Commit directly to the main branch** seçili kalsın.
5. Birkaç saniye sonra yayınlanan sitede (GitHub Pages adresi) kendi kartını gör.

> İki kişi aynı anda düzenlerse GitHub "bu dosya değişti, yenile" uyarısı verebilir — bu normaldir ve
> tam da **değişiklik yönetiminin** neden gerektiğini gösterir. Sayfayı yenileyip satırını tekrar ekle.

## Sunumda hoca/sunucu ne gösterir?

- **Commit geçmişi:** Depoda **Commits** (ya da `git log --oneline`) → her öğrencinin commit'i,
  adı ve saatiyle sırayla. "Kim, ne zaman, ne değiştirdi hepsi kayıtlı."
- **git blame:** `mesajlar.js` dosyasında **Blame** görünümü → her satırın yanında onu ekleyen
  öğrencinin adı ve commit'i. "Bir satırın sorumlusunu anında buluyoruz."
- İstenirse bir öğrencinin commit'ine tıklayıp **diff**'ini (eklenen yeşil satır) gösterirsiniz.

## Öğrenciden istenen 2 ekran görüntüsü

1. **Kendi commit'i:** Commit'ten sonra GitHub'da kendi değişikliğinin göründüğü ekran —
   ya commit sayfası (yeşil eklenen satır + kendi adı) ya da Commits listesinde kendi satırı.
2. **git blame:** `mesajlar.js` Blame görünümünde, kendi eklediği satırın yanında kendi adının/commit'inin
   göründüğü ekran.

Bu 2 görüntü, hem "ben bir değişiklik yapıp sürüm kontrolüne işledim" (katılım) hem de
"sürüm kontrolü kimin ne yaptığını kaydediyor" (konunun özü) kanıtını verir — yeterlidir.

## Kurulum (siz, ders öncesi)

1. Bu klasörü bir GitHub deposuna koyun (web'den "Add file → Upload files" ya da git ile push).
2. Depo **Public** olsun, **Settings → Pages**'ten `main` dalını yayınlayın (site adresi oluşur).
3. Öğrencileri **collaborator** eklemenize gerek yok; isterseniz herkes kendi hesabından
   depoyu **fork** edip PR açar (daha ileri seviye), ya da sınırlı sayıda kişiyi collaborator ekleyip
   doğrudan commit attırırsınız. Basit tutmak için: birkaç gönüllüyü collaborator ekleyip canlı yaptırın,
   gerisini izlesin.
