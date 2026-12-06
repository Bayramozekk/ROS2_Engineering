# 02.01 – ROS 2 Mimarisi, Hesaplama Grafiği (Computation Graph) ve `turtlesim` İncelemesi

- **Modül:** Aşama 2 – ROS 2 Temelleri
- **Ortam:** Ubuntu 22.04 LTS • ROS 2 Humble Hawksbill
- **Ön Koşul / Bağlantılı Not:** [[01_05_Networking_IPC_and_DDS_Basics]]
- **Etiketler:** #ros2 #architecture #computation-graph #node #topic #service #action #turtlesim

![[02_01_ROS2_Architecture_and_Computation_Graph.png]]

---

## 1. ROS 2 Nedir ve Hangi Problemleri Çözer?

Adında *Operating System* geçse de **ROS 2 bir işletim sistemi değildir** (işletim sistemimiz Ubuntu 22.04'tür). ROS 2, robotik uygulamalar için geliştirilmiş bir **Middleware (Ara Katman)** ve **Yazılım Geliştirme Çatısıdır (Framework)**.

### Çözdüğü 3 Temel Mühendislik Problemi
1. **Hata İzolasyonu (Monolitik Çöküşü Önleme):** Tüm robot kodunu tek bir dev dosyada yazmak yerine her görevi (kamera, LiDAR, şerit takibi, motor kontrol) ayrı bir süreç (*Process / Node*) haline getirir. Bir düğüm çökse bile diğerleri çalışmaya devam eder.
2. **Dil Bağımsızlığı (Python ↔ C++):** Yapay zeka ekibi Python (`rclpy`), düşük gecikmeli motor kontrol ekibi C++ (`rclcpp`) yazabilir; ROS 2 alt katmanı sayesinde iki farklı dildeki düğümler sorunsuz veri paylaşır.
3. **Modülerlik ve Hazır Ekosistem:** Dünya genelinde geliştirilmiş sensör sürücüleri, navigasyon (Nav2) ve haritalama paketleri standart arayüzlerle projeye eklenebilir.

---

## 2. ROS 2 Katmanlı Mimarisi (*Layered Architecture*)

Yazdığın Python veya C++ kodu donanıma ve diğer düğümlere aşağıdaki 5 yazılım katmanından geçerek ulaşır:

| Katman | Adı | Görevi |
| :--- | :--- | :--- |
| **1. Uygulama** | Kullanıcı Düğümleri | Senin yazdığın Python veya C++ robotik yazılımları (`lane_detector_node` vb.). |
| **2. Client Library** | `rclpy` (Python) / `rclcpp` (C++) | Programlama diline özel ROS 2 kütüphaneleri. |
| **3. Ortak Çekirdek** | `rcl` (*ROS Client Library*) | Tüm dillerin ortak kullandığı C tabanlı temel ROS 2 mantığı. |
| **4. Ara Katman Soyutlaması** | `rmw` (*ROS Middleware Interface*) | ROS 2'yi belirli bir DDS sağlayıcısına bağımlı olmaktan kurtaran soyutlama katmanı. |
| **5. Haberleşme Motoru** | **DDS** (*Fast DDS / Cyclone DDS*) | Merkeziyetsiz otomatik keşif (UDP Multicast) ve gerçek zamanlı veri dağıtımı. |

---

## 3. Hesaplama Grafiği (*Computation Graph*) ve 4 Temel Yapı Taşı

Çalışan bir ROS 2 sistemindeki düğümlerin ve aralarındaki haberleşme kanallarının bütününe **Computation Graph (Hesaplama Grafiği)** denir.

| Yapı Taşı | Çalışma Modeli | Ne Zaman Seçilir? | Otonom Araç (KATOT) Örneği |
| :--- | :--- | :--- | :--- |
| **Node** (*Düğüm*) | Bağımsız çalışan tekil program | Her ayrı robotik sorumluluk için | `camera_node`, `lidar_node`, `motor_controller` |
| **Topic** (*Konu*) | **Publish / Subscribe** (Sürekli, tek yönlü akış) | Sensör verisi veya sürekli akan kontrol komutları | `/lidar/scan` (20 Hz), `/camera/image_raw`, `/cmd_vel` |
| **Service** (*Servis*) | **Request / Response** (Kısa istek → tek yanıt) | Hızlı, anlık sorgu veya durum değiştirme komutları | `/reset_odometry`, `/enable_motors`, `/clear` |
| **Action** (*Eylem*) | **Goal / Feedback / Result** (Uzun, iptal edilebilir görev) | Uzun süren ve ilerleme yüzdesi (*feedback*) gereken görevler | `/park_et` (50m ileri park et: %20, %50, %100) |

> **Parameter (Parametre):** Her düğümün çalışma zamanında tuttuğu yapılandırma ayarlarıdır (örn. `max_speed: 15.0`, `background_r: 69`).

### Kritik Ayrım: Veri Tipi ile Kanal Adını Karıştırmamak
- **Kanal Adı (Topic / Service / Action Name):** Verinin aktığı adres yoludur; `/` ile başlar (örn. `/turtle1/cmd_vel`, `/lidar/scan`).
- **Mesaj Tipi (Interface / Message Type):** O kanaldan akan verinin şablonudur (örn. `geometry_msgs/msg/Twist`, `sensor_msgs/msg/LaserScan`, `std_msgs/msg/Int32`).

---

## 4. `turtlesim` Canlı İnceleme ve Temel CLI Komutları

`turtlesim` uygulamasında `/teleop_turtle` düğümü klavye ok tuşlarını okuyup **`/turtle1/cmd_vel`** Topic'ine **`geometry_msgs/msg/Twist`** mesajı yayınlar; `/turtlesim` düğümü bu Topic'e abone olup kaplumbağayı hareket ettirir:
- `linear.x`: İleri / geri doğrusal hız.
- `angular.z`: Kendi ekseni etrafında sola / sağa dönüş hızı (örneğin sol oka basıldığında `angular.z: 2.0`).

### Mühendis Röntgen Komutları

| Komut | Açıklama ve Parametre Mantığı |
| :--- | :--- |
| `ros2 run <paket> <dosya>` | Belirtilen paketin içindeki çalıştırılabilir düğümü başlatır (örn. `ros2 run turtlesim turtlesim_node`). |
| `ros2 node list` | Ağda o an aktif olan tüm düğümleri listeler. |
| `ros2 node info /<dugum>` | Seçilen düğümün abone olduğu (Subscribers), yayınladığı (Publishers), servis ve aksiyonlarını gösterir. |
| `ros2 topic list -t` | Aktif tüm Topic'leri listeler. **`-t` (`--show-types`)** her Topic'in mesaj tipini yanında gösterir. |
| `ros2 topic echo /<topic>` | Seçilen Topic üzerinden akan canlı veriyi terminale basar (`Ctrl + C` ile durdurulur). |
| `ros2 topic hz /<topic>` | Bir Topic'e saniyede kaç mesaj geldiğini (frekans / Hz) ölçer. |
| `rqt_graph` | Düğümler ve Topic'ler arasındaki canlı bağlantıyı görsel diyagram olarak çizer. |

---

## 5. Sık Yapılan Hatalar (Pitfalls)

1. **Topic, Service ve Action seçimini karıştırmak:**
   - Sürekli akan sensör verisi (LiDAR, kamera) → Her zaman **Topic**.
   - Anlık tek cevaplı işlem (sıfırla, motoru aç) → **Service**.
   - Uzun süren, ara yüzde (*feedback*) veren ve iptal edilebilen görev (otonom park, hedefe sürüş) → **Action**.
2. **Mesaj tipini (`Int32`, `Twist`) Service/Topic sanmak:** `std_msgs/msg/Int32` bir Service değil, bir **mesaj veri tipidir**.
3. **Odak penceresi hatası (`teleop_key`):** Ok tuşlarına basarken imleç mavi `turtlesim` penceresinde değil, `turtle_teleop_key` çalışan terminalde olmalıdır.

---

## 6. Etkileşimli Tekrar Materyali

- **Konu Tekrar Testi:** [[02_01_ROS2_Architecture_Interactive_Quiz.html]]
  *(Obsidian'da bağlantıya sağ tıklayıp **"Varsayılan uygulamada aç"** seçeneğiyle tarayıcıda çözebilirsin.)*
