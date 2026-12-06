# ROS 2 Engineering Learning Progress

- **Son Güncelleme Tarihi:** 2026-12-05
- **Oturum Numarası:** 06 (Aşama 2 – Birim 2.1 Tamamlandı)
- **Mevcut Modül ve Konu:** Aşama 2 – Birim 2.1 Tamamlandı (Birim 2.2'ye geçiş bekleniyor)
- **Genel Eğitim İlerlemesi:** %30 (Aşama 1: %100 Tamamlandı • Aşama 2: 1/5 birim tamamlandı)
- **Sonraki Oturum Etkinliği:** Aşama 2 – Birim 2.2 (ROS 2 Workspace, `colcon build` ve Kendi İlk Python Paketimizi Oluşturma)

---

## 1. Öğrenci Profili (Student Profile)
- **Bölüm / Seviye:** Yazılım Mühendisliği 1. sınıf
- **Donanım:** Lenovo LOQ 15IRX9 (Intel Core i7-13650HX, NVIDIA RTX 3050 6GB)
- **İşletim Sistemi:** Ubuntu 22.04.5 LTS (`jammy`)
- **ROS 2 Ortamı:** ROS 2 Humble Hawksbill (`ros2 doctor`: All 5 checks passed), `colcon` kurulu
- **Geliştirme Araçları:** Python 3.10.12, Git 2.34.1, VS Code, Obsidian (Vault: `~/ROS2_Engineering`, GitHub'a bağlı)
- **Mevcut Bilgi Düzeyi:**
  - Aşama 1 (Teknik Altyapı): Tamamlandı (Linux, İzinler/APT, Git/GitHub, Python OOP/Callback, Ağ/IPC/DDS)
  - Aşama 2 (ROS 2 Temelleri): ROS 2 katmanlı mimarisi, Computation Graph ve `turtlesim` CLI incelemesi tamamlandı
  - Simülasyon: Bilgi yok (Aşama 4'te ele alınacak)
- **Nihai Hedef:** ROS 2 mimarisini derinlemesine kavrayıp bağımsız robotik yazılım geliştirebilmek; KATOT insansız araç geliştirme ekibinde etkin rol almak.

## 2. Müfredat İlerlemesi (Curriculum Progress)
- **Tamamlanan Modüller / Birimler:**
  - **Aşama 1 (Tamamlandı):**
    - Birim 1.1: [[01_01_Linux_Filesystem_and_Environment]]
    - Birim 1.2: [[01_02_Linux_Permissions_and_APT]]
    - Birim 1.3: [[01_03_Git_GitHub_and_Backup]]
    - Birim 1.4: [[01_04_Python_OOP_and_Callbacks]]
    - Birim 1.5: [[01_05_Networking_IPC_and_DDS_Basics]]
  - **Aşama 2 (Devam Ediyor):**
    - Birim 2.1: [[02_01_ROS2_Architecture_and_Computation_Graph]]
- **Üzerinde Çalışılan Konu:** Birim 2.2'ye geçiş onayı bekleniyor
- **Henüz Başlanmamış Birimler:** Birim 2.2, 2.3, 2.4, 2.5 • Aşama 3, 4, 5
- **Tekrar Çizelgesi (Spaced Repetition):**
  - Kullanıcı talebiyle geri dönüş tekrarları geçici olarak ertelendi; istendiğinde yeniden aktif edilecek.

## 3. Bilgi ve Yeterlilik Değerlendirmesi (Knowledge Assessment)
- **İyi Anlaşılan Kavramlar:** Linux temel komutlar, `~/.bashrc`, Underlay/Overlay, `rwx`/`chmod`, `apt`, Git/GitHub akışı, callback referansı (`self.oku`), `turtlesim` çoklu terminal çalıştırma, `ros2 topic echo` ile canlı `geometry_msgs/msg/Twist` verisini gözlemleme.
- **Kısmen Anlaşılan / Pekiştirilecek Kavramlar:**
  - **Topic / Service / Action** seçim mantığı (sürekli sensör akışı = Topic, kısa istek/yanıt = Service, uzun/feedback'li görev = Action).
  - **Kanal Adı** (`/turtle1/cmd_vel`) ile **Mesaj Veri Tipi** (`geometry_msgs/msg/Twist`, `std_msgs/msg/Int32`) arasındaki ayrım.

## 4. Uygulamalı Deneyim (Practical Experience)
- **Tamamlanan Alıştırmalar:** Aşama 1 tüm pratikleri + `turtlesim_node`, `turtle_teleop_key` ve `ros2 topic echo /turtle1/cmd_vel` 3 terminalli canlı ROS 2 ağı incelemesi.
- **Tamamlanan Projeler:** Yok (Aşama 2 sonunda ilk mini proje yapılacak)
- **Öğrenilen ROS 2 Komutları:** `ros2 run`, `ros2 node list`, `ros2 node info`, `ros2 topic list -t`, `ros2 topic echo`, `ros2 topic hz`, `rqt_graph`.

## 5. Öğrenme Tercihleri (Learning Preferences)
- **Hız / Tempo:** Pratik ve net ilerleme; geri dönüş tekrarları geçici olarak kapalı.
- **Not Tutma:** Her birimde doğrudan indirilebilir `.md` ders notu, `.png` diyagram, `.html` test ve güncel `ROS2_LEARNING_PROGRESS.md` dosyası sunulacak.

## 6. SONRAKİ OTURUM TALİMATLARI (NEXT SESSION INSTRUCTIONS)
- **Devam Edilecek Tam Konu:** Aşama 2 – Birim 2.2: ROS 2 Workspace, `colcon build` ve Kendi İlk Python Paketimizi (`ament_python`) Oluşturma
- **En Son Açıklanan Kavram:** Birim 2.1 ROS 2 katmanlı mimarisi, `turtlesim` canlı `Twist` akışı ve Topic/Service/Action ayrımı
- **Bir Sonraki Adım:** Birim 2.2 öğretimine (Bölüm 1) başla; temiz bir çalışma alanı (workspace) kurup `package.xml`, `setup.py` ve `colcon build` mantığını öğret.
