  Bu dosyaya web projesi dersi boyunca hafta hafta yapay zekaya yazdığımız promptları ve bize verdiği cevapları ve bu cevaplardan nasıl faydalandığımızı not edeceğiz.
  
  16 Ekim Görevi
  Ai ya sorduğum soru ve bu cevabı nasıl kullandım:

  1) Projenin fikrini yapay zekaya sormak yerine kendim buldum ve gerek kalmadı.
  2) Açıklayıcı anlatım ve öyküleyici anlatımın türkçede hangi kategoride yer aldığını ve o kategorinin tamamını sordum. Bana Temel anlatım biçimlerini öğretti ve bu bilgileri projeme ekledim.

6 Kasım görevi yapay zeka sorduğum sorular:

1) Html ve CSS için metin alanı oluşturma ve sol tarafına seçenek oluşturma kutusu nasıl oluşturulur diye sordum. Cevap: Radio buttonundan ve text inputtan oluşan seçenekli bir yazma kutusu kodu oluşturdu.

2) ikiside birbirinden farklı olacak şekilde iki sekmeli site nasıl yazılır diye sordum. cevabı: class="nav-link active", onclick="switchTab('...')": gibi java script kodlarını kullanarak bir kod oluşturdu.

3) CSS yapımında header kısmını falan kendim yapsamda metin kutusu ve seçenek oluşturma kodunu yapay zekaya sorup büyük çoğunluğunu ona yaptırdım.

   11 Aralık Ai Ödevi Yapay Zeka:

   Ne Sordum: Yapay zeka siteme kullanıcı etkileşimi, sıralama (sorting) ekleme istiyorum. Ne tür kodlar kullanmam gerekir html ve css olarak bana anlatabilirmisin?

   Ne cevap verdi:

Bir web sitesinde sıralama (sorting) ve kullanıcı etkileşimi oluştururken görev dağılımı şu şekilde yapılır: **HTML** butonları ve kartları oluşturur, **CSS** bunlara modern bir görünüm ve tıklama/üzerine gelme etkileşimleri kazandırır. Ancak öğeleri alfabetik, puana veya tarihe göre gerçekten yeniden sıralamak için HTML ve CSS tek başına yeterli değildir; sıralama mantığı için küçük bir **JavaScript** koduna da ihtiyaç duyulur.

Yapay zeka araçlarını veya modellerini listelediğin bir site için temiz ve çalışır bir yapı kurabilirsin.

---

### 1. HTML: Sıralama Kontrolü ve Veri Kartları

Sıralama yapabilmek için her kartın içine `data-*` (özel veri) öznitelikleri eklemek en pratik yöntemdir. Böylece kartın adını, puanını veya tarihini kod tarafında kolayca okuyabilirsin.

```html
<div class="kontrol-paneli">
  <label for="sirala">Sırala:</label>
  <select id="sirala" class="siralama-secici">
    <option value="varsayilan">Önerilen</option>
    <option value="puan-azalan">Puana Göre (Yüksekten Düşüğe)</option>
    <option value="isim-artan">İsme Göre (A-Z)</option>
  </select>
</div>

<div id="arac-listesi" class="kart-izgarasi">
  <div class="ai-kart" data-isim="ChatBot Pro" data-puan="4.8">
    <h3>ChatBot Pro</h3>
    <p>Metin ve kod üretimi</p>
    <span class="puan">★ 4.8</span>
  </div>

  <div class="ai-kart" data-isim="ArtGen AI" data-puan="4.5">
    <h3>ArtGen AI</h3>
    <p>Görsel oluşturma aracı</p>
    <span class="puan">★ 4.5</span>
  </div>

  <div class="ai-kart" data-isim="VoiceSynth" data-puan="4.9">
    <h3>VoiceSynth</h3>
    <p>Gerçekçi seslendirme</p>
    <span class="puan">★ 4.9</span>
  </div>
</div>

```

---

### 2. CSS: Görünüm ve Kullanıcı Etkileşimi

Kullanıcının siteyle etkileşimde olduğunu hissetmesi için **CSS Grid** ile düzenli bir yapı kurup `:hover`, `:focus` ve `transition` özellikleriyle akıcı animasyonlar ekleyebilirsin.

```css
.kontrol-paneli {
  margin-bottom: 20px;
  display: flex;
  align-items: center;
  gap: 10px;
  font-family: sans-serif;
}

.siralama-secici {
  padding: 8px 14px;
  border: 1px solid #d1d5db;
  border-radius: 8px;
  background-color: #fff;
  cursor: pointer;
  transition: border-color 0.2s, box-shadow 0.2s;
}

/* Seçiciye tıklandığında odak efekti */
.siralama-secici:focus {
  outline: none;
  border-color: #6366f1;
  box-shadow: 0 0 0 3px rgba(99, 102, 241, 0.2);
}

.kart-izgarasi {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(220px, 1fr));
  gap: 16px;
  font-family: sans-serif;
}

.ai-kart {
  padding: 18px;
  border: 1px solid #e5e7eb;
  border-radius: 12px;
  background-color: #ffffff;
  cursor: pointer;
  transition: transform 0.2s ease, box-shadow 0.2s ease, border-color 0.2s ease;
}

/* Kartın üzerine gelindiğinde yükselme efekti */
.ai-kart:hover {
  transform: translateY(-4px);
  box-shadow: 0 10px 20px rgba(0, 0, 0, 0.08);
  border-color: #6366f1;
}

.puan {
  display: inline-block;
  margin-top: 8px;
  font-weight: bold;
  color: #f59e0b;
}

```

---

### 3. JavaScript: Sıralamayı Gerçekleştiren Kod

HTML'deki `<select>` menüsü değiştiğinde kartları `data-puan` veya `data-isim` değerlerine göre sıralayıp ekrana yeniden yerleştiren temel kod:

```javascript
const secici = document.getElementById("sirala");
const liste = document.getElementById("arac-listesi");

secici.addEventListener("change", () => {
  const kartlar = Array.from(liste.querySelectorAll(".ai-kart"));
  const kriter = secici.value;

  kartlar.sort((a, b) => {
    if (kriter === "puan-azalan") {
      return parseFloat(b.dataset.puan) - parseFloat(a.dataset.puan);
    }
    if (kriter === "isim-artan") {
      return a.dataset.isim.localeCompare(b.dataset.isim, "tr");
    }
    return 0;
  });

  // Sıralanan kartları listeye yeni sırayla ekle
  kartlar.forEach(kart => liste.appendChild(kart));
});

```

> **Sadece HTML ve CSS ile sıralama mümkün mü?**
> Flexbox'taki `order` özelliği ve gizli `<input type="radio">` etiketleri (`:checked` seçicisi) kullanılarak sabit 2-3 öğe için hileli bir sıralama yapılabilir. Ancak yeni yapay zeka araçları eklendikçe bu yöntem yönetilemez hale gelir; gerçek projelerde yukarıdaki gibi hafif bir JavaScript kullanmak standarttır.


Ne Sordum: Yapay zeka siteme arama çubuğu istiyorum. Ne tür kodlar kullanmam gerekir html ve css olarak bana anlatabilirmisin?

Ne Cevap Verdi: Arama çubuğu oluştururken HTML metin giriş alanını ve arama ikonunu tanımlar, CSS bu alana modern bir görünüm ve odaklanma (:focus-within) efektleri kazandırır. Kullanıcının yazdığı kelimeye göre kartları anlık olarak filtrelemek için ise yine birkaç satırlık JavaScript kodu gerekir.
Bir önceki adımdaki yapay zeka kartlarıyla uyumlu çalışacak temiz bir arama çubuğu yapısı şu şekilde kurulabilir:
1. HTML: Arama Alanı ve İkon Yapısı
<input type="search"> kullanmak, standart metin kutusuna (type="text") göre daha avantajlıdır; çoğu tarayıcıda metni tek tıkla silen bir "X" butonu ve mobil klavyelerde "Ara" tuşu otomatik olarak gelir.
<div class="arama-kapsayici">
  <!-- Arama ikonu (SVG) -->
  <svg class="arama-ikonu" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
    <circle cx="11" cy="11" r="8"></circle>
    <line x1="21" y1="21" x2="16.65" y2="16.65"></line>
  </svg>

  <input
    type="search"
    id="arama-kutusu"
    class="arama-girdisi"
    placeholder="Yapay zeka aracı veya kategori ara..."
    aria-label="Yapay zeka aracı ara"
  />
</div>

<!-- Sonuç bulunamadığında gösterilecek mesaj (başlangıçta gizli) -->
<p id="sonuc-yok" class="sonuc-yok" hidden>Aramanızla eşleşen bir araç bulunamadı.</p>

2. CSS: Modern Görünüm ve Etkileşim
Kullanıcı kutuya tıkladığında sadece metin alanının değil, kapsayıcı çerçevenin ve ikonun da renk değiştirmesi için :focus-within seçicisi kullanılır.
.arama-kapsayici {
  position: relative;
  display: flex;
  align-items: center;
  max-width: 420px;
  margin-bottom: 20px;
  background-color: #ffffff;
  border: 1.5px solid #d1d5db;
  border-radius: 12px;
  padding: 0 14px;
  transition: border-color 0.2s ease, box-shadow 0.2s ease;
}

/* Kutunun içine tıklandığında tüm kapsayıcı parlar */
.arama-kapsayici:focus-within {
  border-color: #6366f1;
  box-shadow: 0 0 0 4px rgba(99, 102, 241, 0.15);
}

.arama-ikonu {
  width: 18px;
  height: 18px;
  color: #9ca3af;
  flex-shrink: 0;
  transition: color 0.2s ease;
}

/* Yazı yazılırken ikonun rengi de vurgulanır */
.arama-kapsayici:focus-within .arama-ikonu {
  color: #6366f1;
}

.arama-girdisi {
  width: 100%;
  padding: 12px 10px;
  border: none;
  outline: none;
  background: transparent;
  font-size: 15px;
  font-family: sans-serif;
  color: #111827;
}

.arama-girdisi::placeholder {
  color: #9ca3af;
}

.sonuc-yok {
  font-family: sans-serif;
  color: #6b7280;
  margin-top: 12px;
}

3. JavaScript: Canlı (Anlık) Arama Filtrelemesi
Kullanıcı her harfe bastığında input olayı tetiklenir ve hem kart başlığına hem de açıklamasına göre eşleşmeyen kartlar gizlenir:
const aramaKutusu = document.getElementById("arama-kutusu");
const sonucYokMesaji = document.getElementById("sonuc-yok");
const kartlar = document.querySelectorAll(".ai-kart");

aramaKutusu.addEventListener("input", () => {
  const aranan = aramaKutusu.value.trim().toLocaleLowerCase("tr");
  let gorunenSayisi = 0;

  kartlar.forEach(kart => {
    const icerik = kart.textContent.toLocaleLowerCase("tr");
    const eslesti = icerik.includes(aranan);

    kart.style.display = eslesti ? "" : "none";
    if (eslesti) gorunenSayisi++;
  });

  // Hiç sonuç kalmazsa uyarı mesajını göster
  sonucYokMesaji.hidden = gorunenSayisi > 0;
});

> Türkçe karakter ipucu: Küçük/büyük harf dönüşümünde standart toLowerCase() yerine toLocaleLowerCase("tr") kullanmak, "İ / i" ve "I / ı" harflerinde arama hatalarını önler.
>
> 






