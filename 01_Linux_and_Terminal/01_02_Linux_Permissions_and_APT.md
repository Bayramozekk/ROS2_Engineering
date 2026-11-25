
# 01.02 – Linux Dosya İzinleri (`rwx`, `chmod`, `sudo`) ve Paket Yönetimi (`apt`)

- **Modül:** Aşama 1 – Teknik Altyapı
- **Ortam:** Ubuntu 22.04 LTS • ROS 2 Humble Hawksbill
- **Ön Koşul / Bağlantılı Not:** [[01_01_Linux_Filesystem_and_Environment]]
- **Etiketler:** #linux #permissions #apt #ros2-altyapi

![[01_02_Linux_Permissions_and_APT.png]]

---

## 1. Linux Dosya İzinleri Anatomisi (`ls -l`)
`ls -l` çıktısının en solundaki 10 karakterlik ifade (`drwxr-xr-x` veya `-rw-r--r--`) bir öğenin güvenlik kimliğini belirler:

| Konum | Anlamı | Açıklama |
| :--- | :--- | :--- |
| **1. Karakter** | Dosya Türü | `d` = Klasör (*directory*), `-` = Normal dosya |
| **2–4. Karakter** | **Owner / User (`u`)** | Dosyanın sahibi (örn. `bayram`) |
| **5–7. Karakter** | **Group (`g`)** | Dosyanın bağlı olduğu kullanıcı grubu |
| **8–10. Karakter** | **Others (`o`)** | Sistemdeki diğer tüm kullanıcılar |

### İzin Harfleri ve Sayısal (Octal) Karşılıkları

| Harf | İngilizce / Türkçe | Sayısal Değer | Dosyada Etkisi | Klasörde Etkisi |
| :--- | :--- | :---: | :--- | :--- |
| **`r`** | *Read* (Okuma) | **4** | İçeriği okuma (`cat`) | İçindekileri listeleme (`ls`) |
| **`w`** | *Write* (Yazma) | **2** | Değiştirme / silme | Yeni dosya ekleme / silme |
| **`x`** | *Execute* (Çalıştırma) | **1** | Program/betik olarak çalıştırma (`./dosya`) | Klasörün içine girme (`cd`) |
| **`-`** | İzin Yok | **0** | İlgili yetki kapalı | İlgili yetki kapalı |

> **Hızlı Hesap:** Her 3'lü grubun sayısal değerleri toplanır. Örnek: `rwx` = 4+2+1 = **7**, `r-x` = 4+0+1 = **5**, `rw-` = 4+2+0 = **6**, `r--` = 4+0+0 = **4**.

---

## 2. İzin Değiştirme (`chmod`) ve Yönetici Yetkisi (`sudo`)

### `chmod` (*Change Mode*) Kullanımı
- **Sembolik Yöntem:**
  - `chmod +x node.py` → Herkese çalıştırma (`x`) izni ekler.
  - `chmod u+x node.py` → Sadece dosya sahibine (`u`) çalıştırma izni ekler.
  - `chmod -w ayar.yaml` → Yazma iznini kaldırır.
- **Sayısal Yöntem:**
  - `chmod 755 node.py` → `rwxr-xr-x` (Çalıştırılabilir betikler için standart).
  - `chmod 744 node.py` → `rwxr--r--` (Sadece sahibi çalıştırabilir).
  - `chmod 644 config.yaml` → `rw-r--r--` (Normal metin/ayar dosyası).

### `sudo` (*SuperUser Do*) ve Kritik ROS 2 Kuralı
- `/opt` veya `/etc` gibi sistem dizinlerinde değişiklik yapmak ve `apt` ile paket kurmak için `sudo` ile geçici `root` (yönetici) yetkisi alınır.
- **Kritik Kural:** Kendi ROS 2 çalışma alanında (`~/ros2_ws`) dosya oluştururken veya `colcon build` çalıştırırken **asla `sudo` kullanma**. Aksi halde oluşan dosyaların sahibi `root` olur ve sonraki derlemelerde sürekli `Permission denied` hatası alırsın.

---

## 3. Paket Yönetimi (`apt` – *Advanced Package Tool*)
Ubuntu'da ROS 2 paketlerini ve tüm bağımlılıklarını (*dependencies*) resmi depolardan yönetmek için kullanılır. ROS 2 Humble paketleri **`ros-humble-<paket-adi>`** kalıbıyla adlandırılır.

| Komut | Görevi | `sudo` Gerekir mi? |
| :--- | :--- | :---: |
| `sudo apt update` | Resmi depolardaki güncel paket listesini (kataloğu) yeniler (**program kurmaz/yükseltmez!**) | Evet |
| `sudo apt upgrade` | Halihazırda kurulu paketlerin yeni sürümlerini indirip yükler | Evet |
| `apt search <kelime>` | Paket kataloğunda arama yapar (örn. `apt search ros-humble-turtlesim`) | **Hayır** |
| `sudo apt install <paket>` | İstenen paketi ve bağımlılıklarını kurar | Evet |
| `sudo apt remove <paket>` | Kurulu paketi sistemden kaldırır | Evet |

> **Doğru Kurulum Sırası:** Yeni bir ROS 2 paketi kurmadan önce daima `sudo apt update` → ardından `sudo apt install ros-humble-<paket>` çalıştırılır.

---

## 4. Robotik ve Otonom Araç Bağlantısı
- **Python Düğümleri:** `./robot_node.py` olarak çalıştırılacak betiklerde `x` izni yoksa `Permission denied` alınır → `chmod +x robot_node.py`.
- **Sensör ve Seri Portlar (`/dev/ttyUSB0`):** Otonom araçta USB LiDAR veya mikrodenetleyiciye bağlanırken `Permission denied: /dev/ttyUSB0` hatası alınırsa sebebi aygıt izinleri veya kullanıcının `dialout` grubunda olmamasıdır.

---

## 5. Sık Yapılan Hatalar (Pitfalls)
1. **`chmod +x /dosya.py` yazmak (Nokta eksikliği):** Başında `.` olmadan `/` yazmak mutlak yol (kök dizin) anlamına gelir ve `No such file or directory` hatası verir. Doğrusu `chmod +x dosya.py` veya `chmod +x ./dosya.py` olmalıdır.
2. **`apt update` ile `apt upgrade` komutlarını karıştırmak:** `update` yalnızca depo kataloğunu tazeler; kurulu paketleri güncelleyen `upgrade` komutudur.
3. **Çalışma alanında `sudo` kullanmak:** `~/ros2_ws` içinde `sudo colcon build` çalıştırmak dosya sahipliğini `root` kullanıcısına geçirerek izin hatalarına yol açar.

---

- **Konu Tekrar Testi:** [[01_02_Linux_Permissions_APT_Interactive_Quiz.html]]