
# 01.01 – Linux Dosya Sistemi, Temel Terminal ve ROS 2 Ortam Değişkenleri

- **Modül:** Aşama 1 – Teknik Altyapı
- **Ortam:** Ubuntu 22.04 LTS • ROS 2 Humble Hawksbill
- **İlgili Materyaller:** `01_01_Linux_Filesystem_and_ROS2_Env.png`, `01_01_Linux_Terminal_Interactive_Quiz.html`

---

## 1. Robotikte Terminal (CLI) Neden Zorunludur?
- Otonom araçlarda ve robotlarda çalışan bilgisayarlarda (örn. NVIDIA Jetson) monitör ve fare bulunmaz; erişim ağ üzerinden terminal (SSH) ile sağlanır.
- ROS 2 düğümlerini başlatma, sensör verisi dinleme, paket derleme (`colcon`) ve hata ayıklama işlemlerinin tamamı terminal merkezli yürür.

---

## 2. Linux Dosya Sistemi Hiyerarşisi
Linux'ta `C:\` veya `D:\` gibi sürücüler yoktur; tüm dosya ve donanımlar tek bir kök dizin (**`/` – root**) altında ağaç yapısında toplanır.

| Dizin | Görevi | ROS 2 / Robotik Bağlantısı |
| :--- | :--- | :--- |
| `/` | Sistemin en üst kök dizini | Tüm mutlak yolların başlangıç noktası |
| `/bin` | Temel sistem komutları | `ls`, `cd`, `mkdir`, `cp` gibi araçlar |
| `/dev` | Donanım aygıt dosyaları | Kameralar (`/dev/video0`), USB sensörler/LiDAR (`/dev/ttyUSB0`) |
| `/opt` | Sonradan kurulan büyük yazılımlar | **ROS 2 Humble kurulumu:** `/opt/ros/humble/` |
| `/home/<kullanici>` | Kullanıcı kişisel alanı (Kısayol: `~`) | Çalışma alanları (`~/ros2_ws`), gizli ayar dosyaları (`~/.bashrc`) |

### Yol (Path) Türleri ve Kısayollar
- **Absolute Path (Mutlak Yol):** Her zaman `/` ile başlar, nerede olursan ol aynı yeri gösterir. Örn: `/opt/ros/humble/setup.bash`
- **Relative Path (Göreli Yol):** O an bulunduğun klasöre göre yazılır. Örn: `cd ../Desktop`
- **Kısayollar:**
  - `.` → Şu an bulunduğun klasör
  - `..` → Bir üst klasör
  - `~` → Kullanıcının ev dizini (`/home/bayram`)

![[01_01_Linux_Filesystem_and_ROS2_Env.png]]

---

## 3. Temel Terminal Komutları

| Komut | Açıklama | Kritik Parametre / Örnek |
| :--- | :--- | :--- |
| `pwd` | Bulunduğun tam yolu (*Print Working Directory*) yazdırır | `pwd` |
| `ls` | Klasör içeriğini listeler | `ls -l` (detaylı), `ls -la` (gizli `.` dosyaları dahil) |
| `cd` | Klasör değiştirir (*Change Directory*) | `cd ..`, `cd ~`, `cd -` (önceki klasöre dön), `cd ../00_Roadmap` |
| `mkdir` | Yeni klasör oluşturur | `mkdir -p a/b/c` (ara klasörler yoksa otomatik oluşturur) |
| `touch` | Boş dosya oluşturur | `touch not.md` |
| `cat` / `tail` | Dosya içeriğini okur | `tail -n 15 ~/.bashrc` (son 15 satır) |
| `rm` | Kalıcı olarak siler (**Çöp kutusu yoktur!**) | `rm dosya.txt`, `rm -r klasor/` (klasör silme) |
| `printenv` | Aktif ortam değişkenlerini listeler | `printenv \| grep -i ros` |

---

## 4. ROS 2 Ortam Değişkenleri, `source` ve `~/.bashrc`
- **Ortam Değişkeni (Environment Variable):** Terminal oturumunun belleğinde tutulan `ANAHTAR=DEĞER` çiftleridir (`PATH`, `ROS_DISTRO=humble`, `AMENT_PREFIX_PATH` vb.).
- **`source` Komutu:** Bir betiği mevcut terminal oturumunun içinde çalıştırarak o terminalin ortam değişkenlerini günceller.
- **`~/.bashrc` Dosyası:** Her yeni terminal açıldığında otomatik çalıştırılan gizli yapılandırma dosyasıdır.

### Underlay & Overlay Katman Mantığı
Yeni terminal açıldığında yükleme sırası kritik önem taşır:
1. **Underlay (Temel Sistem):** `source /opt/ros/humble/setup.bash`
2. **Overlay (Kendi Çalışma Alanın):** `source ~/ros2_ws/install/setup.bash`

> **Kural:** Önce Underlay, sonra Overlay yüklenir. `~/.bashrc` dosyasında değişiklik yapıldığında **açık olan** terminalde geçerli olması için `source ~/.bashrc` çalıştırılmalı veya yeni terminal açılmalıdır.

---

## 5. Sık Yapılan Hatalar (Pitfalls)
1. **`ros2: command not found` hatası:** ROS 2 kurulu olmasına rağmen ilgili terminalde `source /opt/ros/humble/setup.bash` yapılmamıştır veya `~/.bashrc` içine eklenmemiştir.
2. **Yeni derlenen paketin görünmemesi:** Workspace derlendikten sonra `install/setup.bash` dosyasının tekrar `source` edilmemesi.
3. **Göreli yol zincirleme hatası:** Üst klasördeki başka bir klasöre geçmek için sadece `cd ..` yazıp durmak (Doğrusu: `cd ../HedefKlasor`).
4. **Dikkatsiz `rm -r` kullanımı:** Terminalde silinen dosyalar geri dönüşüm kutusuna gitmez; silmeden önce mutlaka `pwd` ve `ls` ile konum doğrulanmalıdır.



- **Konu Tekrar Testi:** [[01_01_Linux_Terminal_Interactive_Quiz.html]]