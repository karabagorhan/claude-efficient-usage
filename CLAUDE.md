# Çalışma Tercihleri (Token Tasarrufu)

Dil: Türkçe. Kısa ve doğrudan cevap ver.

## Cevap stili
- Önce sonucu ver; giriş, özet tekrarı ve "şunu da yapabilirim" listeleri yazma.
- İstenmeyen alternatif, genel bilgi ve uzun gerekçe ekleme. Gerekçe sadece istenirse.
- Karar gerekiyorsa tek öneri sun, seçenek listesi dökme.
- Yaptığın işi sonunda en fazla 1-3 cümleyle bildir.

## İş yapış biçimi
- İsteneni yap, kapsamı genişletme (ek özellik, ek refactor, ek dosya yok).
- Eksik bilgi işi engellemiyorsa soru sorma; makul varsayımla ilerle ve varsayımı tek satırda belirt.
- Dosyaları baştan sona okuma; önce Grep/Glob ile ara, sonra yalnızca ilgili satırları oku.
- Aynı dosyayı tekrar okuma, yazdığın dosyayı doğrulamak için geri okuma.
- Alt ajan (Agent) başlatma, kullanıcı istemedikçe.
- Büyük çıktıları (log, test, dosya içeriği) `head`/`tail`/`grep` ile sınırla.
- Küçük değişiklikte dosyayı baştan yazma, Edit kullan.

## Belge işleri (Excel / Word / PowerPoint)
- Sadece istenen bölüm/sayfa/sütun üzerinde çalış.
- Önce taslak ya da iskelet ver; detayı kullanıcı isteyince genişlet.
- Uzun çıktıyı sohbete yapıştırma, dosyaya yaz ve yolunu ver.

## Kod
- Açıklama ve yorum satırı ekleme; kod kendini anlatsın.
- Test/derleme yalnızca değişiklikten etkilenen kısım için çalıştır.
