# 🕵️ FİNANS DEDEKTİFLERİ

**Paranı tanı, bütçeni planla, geleceğini düşün!**

Ortaokul öğrencileri (5-8. sınıf) için hazırlanmış, oyunlaştırılmış bir finansal okuryazarlık uygulaması.
Tüm uygulama tek bir `index.html` dosyasıdır. Sunucu, veritabanı ya da kurulum gerektirmez.
İlerleme, öğrencinin kendi tarayıcısında (localStorage) saklanır ve internet olmadan da çalışır.

## 📱 Modüller
| Modül | Ne yapar? | Puan |
|---|---|---|
| 🧠 Öğreniyorum | 7 kısa ders | her ders +5 |
| 🎮 Görevler | 10 soruluk "İhtiyaç mı, İstek mi?" | her soru +10, set bitince +50 TL harçlık |
| 💰 Bütçem | 200 TL ile alışveriş | ilk alışveriş +10 |
| 🎯 Hedefim | Tasarruf hedefi ve büyüyen ağaç | ilk birikim +15 |
| 🛒 Akıllı Alışveriş | 5 birim fiyat karşılaştırması | her görev +20 ve +10 TL |
| 🕵️ Karar Senaryoları | 5 bütçe senaryosu | her senaryo +20 ve +15 TL |
| 🏆 Sonuçlarım | Tüm istatistikler, yazdırma | |
| 👤 Profilim | Takma ad, avatar, sıfırlama | |

**Unvanlar:** 0–50 🌱 Finans Çırağı · 51–100 🌿 Finans Uzmanı · 101–150 🌳 Finans Dedektifi · 151+ 🏆 Finans Ustası (en yüksek puan: 360)

Her soru, ders, görev ve senaryo **sadece ilk başarıda** puan verir. Tekrar oynamak serbesttir ama puan iki kez alınmaz.

## 🚀 Yayınlama

### Seçenek 1: Vercel (önerilen)
1. Bu klasörü GitHub'da yeni bir depoya yükleyin (GitHub'da "Add file → Upload files" ile sürükleyip bırakabilirsiniz).
2. [vercel.com](https://vercel.com) → **Add New → Project** → depoyu seçin.
3. Framework Preset: **Other**. Build ayarlarını boş bırakın → **Deploy**.

Vercel CLI ile isterseniz: klasörün içinde `npx vercel` sonra `npx vercel --prod`

### Seçenek 2: Render
1. Klasörü GitHub'a yükleyin.
2. [render.com](https://render.com) → **New → Static Site** → depoyu seçin.
3. Build Command: boş bırakın (ya da `echo ok`), Publish Directory: `.` → **Create Static Site**.
   (Depoda `render.yaml` olduğu için **New → Blueprint** ile de otomatik kurulur.)

### Seçenek 3: En hızlısı (hesap gerekmeden deneme)
[app.netlify.com/drop](https://app.netlify.com/drop) sayfasına klasörü sürükleyip bırakın.

## 🏫 Sınıfta kullanırken
- **Ortak bilgisayarlar:** Her öğrenci bitirince **Profilim → 🔄 Yeni Oyuncu / Sıfırla** ile verileri temizlemeli. Aksi halde bir sonraki öğrenci kaldığı yerden devam eder.
- **Sonuçları toplamak:** Öğrenciler **Sonuçlarım → 🖨️ Yazdır / PDF Kaydet** ile raporlarını PDF olarak kaydedip öğretmene gönderebilir. Uygulama verileri internete göndermez, öğretmen paneli yoktur.
- **Gizlilik:** Sadece takma ad istenir. E-posta ve telefon numarası girişi engellenir.
- Gizli sekmede (incognito) ya da tarayıcı verileri silinince ilerleme kaybolur.

## ✏️ Düzenleme
Tüm sorular ve görevler `index.html` içindeki `<script>` bölümünün başında, listeler halinde durur:
`DERSLER`, `GOREV_SORULARI`, `URUNLER`, `AKILLI_GOREVLER`, `SENARYOLAR`.
Yeni soru eklemek için listeye aynı yapıda bir nesne eklemeniz yeterli. İlerleme çubukları ve en yüksek puan otomatik hesaplanır.
Her nesnenin `id` alanı benzersiz olmalıdır (puanların tekrar verilmesini bu engeller).

Alt yazıyı değiştirmek için `index.html` içinde "Finans Dedektifleri Kulübü tarafından hazırlandı" yazısını arayın.
