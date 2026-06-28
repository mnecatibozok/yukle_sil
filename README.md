# 📦 GitHub Dosya Yöneticisi

Tek bir HTML dosyasından çalışan, kurulum gerektirmeyen tarayıcı tabanlı GitHub dosya yöneticisi.  
Bilgisayarındaki klasörü GitHub reposuna kolayca senkronize etmeni sağlar.

---

## 🖥️ Ekran Görüntüsü

> Çift panel arayüz: sol tarafta bilgisayarın, sağ tarafta GitHub repon.

---

## ✨ Özellikler

- 🔌 **Kurulum yok** — HTML dosyasını tarayıcıda aç, hemen kullan
- 🗂️ **Çift panel** — Yerel klasör ve GitHub reposu yan yana
- 📁 **Klasör ağacı** — Klasörleri aç/kapat, ara, checkbox ile seç
- ⬆️ **4 farklı yükleme modu** — Yalnızca yeniler, seçililer, tümü veya sürükle-bırak
- ↓ **Repo'dan indirme** — Seçili dosyaları bilgisayara çek
- 🗑️ **Toplu silme** — Seçili repo dosyalarını işaretleyip tek commit'te sil
- 🔄 **Akıllı senkronizasyon** — Boyutu değişmiş veya yeni dosyaları otomatik tespit eder
- 🏷️ **Çoklu repo / branch** — Üst çubuktan repo ve branch değiştirebilirsin
- 💾 **Config dosyası** — Bağlantı bilgilerini `ghfm-config.json` olarak kaydet/yükle
- 🔐 **Gizlilik** — Token yalnızca `api.github.com`'a gönderilir, hiçbir sunucuya iletilmez

---

## 🚀 Kullanım

### 1. Gereksinimler

| Gereksinim | Açıklama |
|---|---|
| **Tarayıcı** | Google Chrome veya Microsoft Edge (File System Access API gerektirir) |
| **GitHub Token** | `repo` yetkili Personal Access Token |

> Firefox ve Safari yerel klasör seçimini desteklemez.

### 2. GitHub Personal Access Token Oluşturma

1. GitHub → **Settings** → **Developer settings** → **Personal access tokens** → **Tokens (classic)**
2. **Generate new token** → Note: `ghfm` gibi bir isim ver
3. Scope olarak **`repo`** işaretle
4. Token'ı kopyala (`ghp_...` ile başlar)

### 3. Programa Bağlanma

1. `github-dosya-yoneticisi.html` dosyasını Chrome veya Edge'de aç
2. **Token**, **Repo sahibi (owner)** ve **Repo adı** alanlarını doldur
3. **Branch** alanını doldur (boş bırakırsan default branch otomatik gelir)
4. **Bağlan** butonuna tıkla

---

## 📋 Arayüz Rehberi

### Üst Çubuk

| Öğe | Açıklama |
|---|---|
| 🟢 Bağlı göstergesi | Token ile bağlantı kurulduğunda yeşil yanar |
| `owner/repo · branch` | Aktif bağlantı bilgisi |
| **Repo seç** düğmesi | Hesabındaki tüm repoları listeler, tıklayarak değiştirebilirsin |
| **⚙ Ayarlar** | Bağlantı panelini aç/kapat |

### Bağlantı Paneli

| Alan | Açıklama |
|---|---|
| **Personal Access Token** | GitHub PAT (`ghp_...`) |
| **Repo sahibi** | GitHub kullanıcı adın veya organizasyon adı |
| **Repo adı** | Reponun adı (URL'deki son kısım) |
| **Branch** | Hangi branch üzerinde çalışılacak |
| 📂 Config dosyası yükle | Daha önce kaydedilmiş `ghfm-config.json`'ı yükle |
| 💾 Config dosyası oluştur | Mevcut bilgileri `ghfm-config.json` olarak indir |
| 🗑 localStorage temizle | Tarayıcıda kayıtlı bağlantı bilgilerini sil |

### Çalışma Alanı Ayarları

| Alan | Açıklama |
|---|---|
| **Yükleme hedef klasörü** | Boş bırakırsan dosyalar repo köküne yüklenir. `src/components` gibi bir alt klasör belirtebilirsin |
| **Yok sayılacak desenler** | `node_modules, .git, .DS_Store` — bu klasör/dosyalar göz ardı edilir |
| **Branch** | Bağlandıktan sonra branch değiştirmek için bu dropdown'ı kullan |

### Akıllı İşlem Butonları

| Buton | Ne Yapar |
|---|---|
| 🔄 **Sadece yenileri yükle** | Yerel klasörü tara; repoda olmayan veya boyutu farklı olan dosyaları stage'e ekle |
| ☑️ **Seçilileri yükle (N)** | Sol panelde checkbox ile işaretlenen dosyaları stage'e ekle |
| ⬆️ **Tümünü yükle** | Yerel klasördeki tüm dosyaları (yok sayılanlar hariç) stage'e ekle |
| 🗑 **Repodaki her şeyi sil** | Repo'daki tüm dosyaları silme olarak işaretle |

### Sol Panel — 💻 Bilgisayarım

- **📁 Klasör seç** butonuyla yerel bir klasörü seç
- Klasörler otomatik taranır, ağaç yapısında görüntülenir
- Klasör adına tıklayarak aç/kapat
- Checkbox ile dosya veya klasör seç
- **→ Ekle (N)** butonuyla seçilileri sağ panelin stage'ine gönder
- Dosyaları sağ panele **sürükle-bırak** yapabilirsin

### Sağ Panel — 🐙 Repo

- Repo dosyaları klasör ağacı olarak listelenir
- Checkbox ile silmek istediğin dosyaları işaretle
- **🗑 Sil (N)** — Seçilileri silme olarak stage'e ekle
- **↓ İndir (N)** — Seçili dosyaları bilgisayara indir
- Sol panelden dosyaları buraya **sürükle-bırak** yapabilirsin
- **↻** butonu repoyu yeniler

### Bekleyen Değişiklikler (Stage)

Tüm işlemler burada birikir, tek bir commit ile gönderilir.

| Öğe | Açıklama |
|---|---|
| 🗑 Silinecek | Silme olarak işaretlenen dosya sayısı |
| ⬆ Eklenecek / güncellenecek | Yüklenmeyi bekleyen dosya sayısı |
| **Commit mesajı** | GitHub'a gidecek commit açıklaması (otomatik dolar) |
| 🚀 **Commit & Push** | Tüm değişiklikleri GitHub'a gönder |
| **Temizle** | Stage'i boşalt, değişiklikleri iptal et |

---

## 🔄 Tipik İş Akışları

### Yeni Proje Yüklemek

1. 📁 Klasör seç → proje klasörünü seç
2. `node_modules` ve `.git` yok sayma listesinde olduğundan emin ol
3. ⬆️ **Tümünü yükle** → dosyalar stage'e eklenir
4. Commit mesajını yaz → 🚀 **Commit & Push**

### Sadece Değişen Dosyaları Göndermek

1. 📁 Klasör seç → güncellenmiş proje klasörünü seç
2. 🔄 **Sadece yenileri yükle** → boyutu değişmiş ve yeni dosyalar otomatik tespit edilir
3. Stage'i kontrol et → 🚀 **Commit & Push**

### Belirli Dosyaları Seçerek Göndermek

1. 📁 Klasör seç → proje klasörünü seç
2. Sol panelde istediğin dosya/klasörlerin checkbox'larını işaretle
3. ☑️ **Seçilileri yükle** (ya da pane toolbar'daki **→ Ekle** butonu)
4. 🚀 **Commit & Push**

### Repo'dan Dosya İndirmek

1. Sağ panelde istediğin dosyaları checkbox ile seç
2. Sol panelde bir hedef klasör seç (eğer yoksa)
3. **↓ İndir (N)** → dosyalar yerel klasörün içine kaydedilir

---

## 💾 Config Dosyası

Farklı bilgisayarlarda veya farklı repolarda kullanmak için bağlantı bilgilerini kaydedebilirsin.

```json
{
  "token": "ghp_xxxxxxxxxxxxxxxxxxxx",
  "owner": "kullanici-adi",
  "repo":  "repo-adi",
  "branch": "main"
}
```

- **💾 Config dosyası oluştur** → `ghfm-config.json` indirilir
- **📂 Config dosyası yükle** → JSON dosyasını seçerek alanları otomatik doldur
- Program aynı tarayıcıda tekrar açıldığında `localStorage`'dan otomatik yüklenir

> ⚠️ `ghfm-config.json` dosyası içinde gerçek token bulunur. Bu dosyayı repoya yükleme veya başkalarıyla paylaşma.

---

## ⌨️ Dosya Türü İkonları

Program dosya uzantısına göre otomatik ikon atar:

`🌐 html/htm` · `📜 js/ts/jsx/tsx` · `🎨 css/scss` · `🧾 json` · `📝 md` · `🐍 py` · `🖼️ png/jpg/svg/ico` · `📕 pdf` · `🗜️ zip` · `🎵 mp3/wav` · `⚙️ yml/yaml/bat/sh` · `🔌 ino` · `📄 diğerleri`

---

## 🔐 Güvenlik

- Token **yalnızca** `api.github.com` adresine gönderilir
- Herhangi bir ara sunucu, analitik veya üçüncü taraf servis kullanılmaz
- Tüm kod tek HTML dosyasında, tarayıcıda çalışır — inceleyebilirsin
- `localStorage`'a token kaydedilir; güvenli olmayan bir bilgisayarda **🗑 localStorage temizle** butonunu kullan

---

## 🛠️ Teknik Notlar

| Özellik | Detay |
|---|---|
| **Bağımlılık** | Yok (Google Fonts hariç, sadece görsel) |
| **API** | GitHub REST API v3 |
| **Yerel dosya erişimi** | File System Access API (Chrome/Edge 86+) |
| **Paralel yükleme** | 4 eş zamanlı bağlantı ile hızlı yükleme |
| **Boş repo koruması** | Tüm dosyalar silinirse `.gitkeep` otomatik eklenir |
| **Branch güvenliği** | Commit öncesi branch ref yenilenir (fast-forward çakışması önlenir) |

---

## 📄 Lisans

MIT — Serbestçe kullanabilir, değiştirebilir ve dağıtabilirsin.
