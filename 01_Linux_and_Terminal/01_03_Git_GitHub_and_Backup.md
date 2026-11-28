
# 01.03 – Git, GitHub, `.gitignore` ve Güvenli Yedekleme Akışı

- **Modül:** Aşama 1 – Teknik Altyapı
- **Ortam:** Ubuntu 22.04 LTS • Git • GitHub • Obsidian
- **Ön Koşul / Bağlantılı Not:** [[01_02_Linux_Permissions_and_APT]]
- **Etiketler:** #git #github #version-control #obsidian #ros2-altyapi

![[01_03_Git_Workflow_and_GitHub_Sync.png]]

---

## 1. Git ile GitHub Arasındaki Fark
- **Git (Version Control System – Sürüm Kontrol Sistemi):** Bilgisayarında yerel olarak çalışan, dosyaların tüm geçmişini `.git/` klasöründe saklayan sürüm kontrol aracıdır. **İnternet gerektirmez.**
- **GitHub (Remote Hosting Platform – Uzak Depo Platformu):** Yerel Git depolarını bulutta yedekleyen, ekip çalışmasını (KATOT) ve farklı işletim sistemleri (Ubuntu ↔ Windows) arası senkronizasyonu sağlayan çevrimiçi platformdur.

---

## 2. Git'in 4 Bölgesi ve Veri Akışı
Değişiklikler doğrudan GitHub'a gitmez; 4 kontrollü aşamadan geçer:

1. **Working Directory (Çalışma Dizini):** Dosyaları düzenlediğin normal klasör.
2. **Staging Area (Hazırlık Alanı):** `git add` ile commit'e dahil edilecek dosyaları seçtiğin bekleme istasyonu. Yarım kalmış dosyaları dışarıda bırakıp temiz commit oluşturmanı sağlar.
3. **Local Repository (Yerel Depo):** `git commit` ile alınan kalıcı anlık görüntülerin (*snapshot*) tutulduğu gizli `.git/` dizini.
4. **Remote Repository (Uzak Depo / GitHub):** `git push` ile yüklenen, `git pull` ile çekilen bulut deposu.

---

## 3. Temel Git Komutları

| Komut | Görevi | Parametre / Kullanım Mantığı |
| :--- | :--- | :--- |
| `git config --global user.name "..."` | Git kullanıcı adını tanımlar | `--global`: Tüm projeler için geçerli kılar |
| `git config --global user.email "..."` | Git e-posta adresini tanımlar | Commit sahibini GitHub hesabıyla eşleştirir |
| `git init` | Klasörde yerel Git deposu başlatır | Gizli `.git/` klasörünü oluşturur |
| `git status` | Deponun o anki durumunu gösterir | Değişen, hazırlanan ve takip edilmeyen dosyaları listeler |
| `git add <dosya>` / `git add .` | Değişiklikleri `Staging Area`'ya alır | `.` tüm değişiklikleri seçer |
| `git commit -m "mesaj"` | Yerel depoya kalıcı kayıt (*snapshot*) alır | `-m`: Açıklayıcı commit mesajı ekler (internet gerekmez) |
| `git log --oneline` | Commit geçmişini listeler | `--oneline`: Her commit'i tek satırda özetler |
| `git branch -M main` | Ana dalın adını `main` yapar | Güncel GitHub standardıyla uyum sağlar |
| `git remote add origin <URL>` | Yerel depoyu GitHub deposuna bağlar | `origin`: Uzak deponun standart takma adıdır |
| `git push -u origin main` | Yerel commit'leri GitHub'a gönderir | `-u`: Varsayılan takip bağlantısını kurar (sonrakilerde sadece `git push` yeter) |
| `git pull` | GitHub'daki son değişiklikleri çeker | Oturuma başlarken **her zaman ilk çalıştırılacak** komuttur |

---

## 4. `.gitignore` ve Güvenlik Kuralları

### `.gitignore` İçine Neler Yazılır?
- **ROS 2 Çalışma Alanı:** `build/`, `install/`, `log/` klasörleri (`src/` kaynak kodundan `colcon build` ile yeniden üretilir) ve büyük sensör/simülasyon kayıtları (`.bag`, `.db3`, `.mcap` — GitHub dosya başı 100 MB sınırına takılır).
- **Obsidian Arşivi:** `.obsidian/workspace.json`, `.obsidian/workspace-mobile.json`, `.trash/` (farklı cihazlardaki açık sekme konumlarının gereksiz çakışma yaratmasını önler).

### Güvenlik ve Gizlilik
- Parolalar, API anahtarları ve **GitHub Kişisel Erişim Belirteçleri (PAT / `ghp_...`)** asla depoya eklenmez, sohbetlerde veya ekran görüntülerinde paylaşılmaz.
- Bir anahtar yanlışlıkla commit edilip push edilirse dosyayı sonradan silmek yetmez (eski commit geçmişinde kalır); anahtar GitHub ayarlarından **derhal iptal edilmelidir**.

---

## 5. Çakışma (*Merge Conflict*) Önleme Disiplini
Ubuntu ve Windows (veya ekip arkadaşların) arasında çalışırken uyulması gereken altın sıra:

1. **Başlarken:** `git pull` (Önce buluttaki son hali çek)
2. **Çalışırken:** Dosyaları düzenle, `git status` ile kontrol et
3. **Bitirirken:** `git add .` → `git commit -m "Anlamlı mesaj"` → `git push`

> **Unutma:** `git pull` yapmadan `git push` çalıştırırsan Git eski veriyi sessizce ezmez; push işlemini reddeder (`rejected`) ve aynı satırlar değiştiyse **Merge Conflict** çözmeni ister.

---

- **Konu Tekrar Testi:** [[01_03_Git_GitHub_Interactive_Quiz.html]]
