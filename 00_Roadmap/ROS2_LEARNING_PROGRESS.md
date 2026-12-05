# ROS 2 Engineering Learning Progress

- **Son Güncelleme Tarihi:** 2026-12-05
- **Oturum Numarası:** 05 (Birim 1.4 Tamamlandı)
- **Mevcut Modül ve Konu:** Aşama 1 – Birim 1.4 Tamamlandı (Birim 1.5'e geçiş bekleniyor)
- **Genel Eğitim İlerlemesi:** %20 (Aşama 1: 4/5 birim tamamlandı)
- **Sonraki Oturum Etkinliği:** Aşama 1 – Birim 1.5 (Temel Bilgisayar Ağları ve Süreçler Arası İletişim Mantığı)

---

## 1. Öğrenci Profili (Student Profile)
- **Bölüm / Seviye:** Yazılım Mühendisliği 1. sınıf
- **Donanım:** Lenovo LOQ 15IRX9 (Intel Core i7-13650HX, NVIDIA RTX 3050 6GB)
- **İşletim Sistemi:** Ubuntu 22.04.5 LTS (`jammy`)
- **ROS 2 Ortamı:** ROS 2 Humble Hawksbill (`ros2 doctor`: All 5 checks passed), `colcon` kurulu
- **Geliştirme Araçları:** Python 3.10.12, Git 2.34.1, VS Code, Obsidian (Vault: `~/ROS2_Engineering`, GitHub'a bağlı)
- **Mevcut Bilgi Düzeyi:**
  - Python: Orta seviye (ROS 2 odaklı OOP, miras alma, `super()` ve Callback mimarisi tamamlandı)
  - Linux / Terminal: Dosya sistemi, ortam değişkenleri, izinler (`rwx`/`chmod`) ve `apt` tamamlandı
  - Git / GitHub: 4 bölge akışı, `.gitignore`, uzak depo ve push/pull tamamlandı
  - ROS 2: Aşama 2'ye geçişe 1 birim kaldı
- **Nihai Hedef:** ROS 2 mimarisini derinlemesine kavrayıp bağımsız robotik yazılım geliştirebilmek; KATOT insansız araç geliştirme ekibinde etkin rol almak.

## 2. Müfredat İlerlemesi (Curriculum Progress)
- **Tamamlanan Modüller / Birimler:**
  - Aşama 1 – Birim 1.1: [[01_01_Linux_Filesystem_and_Environment]]
  - Aşama 1 – Birim 1.2: [[01_02_Linux_Permissions_and_APT]]
  - Aşama 1 – Birim 1.3: [[01_03_Git_GitHub_and_Backup]]
  - Aşama 1 – Birim 1.4: [[01_04_Python_OOP_and_Callbacks]]
- **Üzerinde Çalışılan Konu:** Birim 1.5'e geçiş onayı bekleniyor
- **Henüz Başlanmamış Birimler:** Birim 1.5 • Aşama 2, 3, 4, 5
- **Tekrar Çizelgesi (Spaced Repetition):**
  - Kullanıcı hızlanma talebiyle geri dönüş tekrarlarını geçici olarak erteledi; istendiğinde yeniden aktif edilecek.

## 3. Bilgi ve Yeterlilik Değerlendirmesi (Knowledge Assessment)
- **İyi Anlaşılan Kavramlar:** Linux temel komutlar, `~/.bashrc`, Underlay/Overlay, `rwx`/`chmod`, `apt`, Git/GitHub akışı, callback fonksiyonunun parantezsiz (`self.oku`) verilmesi.
- **Kısmen Anlaşılan / Dikkat Edilecek Kavramlar:** `super().__init__()` unutulduğunda üst sınıfın başlamaması (`AttributeError`).
- **Ertelenen Pratikler:** Birim 1.4 `battery_node.py` kodlama görevi (Aşama 2'de doğrudan gerçek ROS 2 Node yazarken pratiğe dökülecek).

## 4. Uygulamalı Deneyim (Practical Experience)
- **Tamamlanan Alıştırmalar:** Obsidian arşiv kurulumu, `~/.bashrc`, `chmod +x`, `apt search`, GitHub ilk/ikinci push, Birim 1.4 debugging kontrolü.
- **Tamamlanan Projeler:** Yok
- **Öğrenilen Kavramlar (Son Oturum):** Inheritance (`class X(Node)`), `super().__init__()`, Event-Driven Callback, Blocking (`time.sleep`) vs Non-Blocking (`spin`).

## 5. Öğrenme Tercihleri (Learning Preferences)
- **Hız / Tempo:** Öğrenci şu an için geri dönüş tekrar sorularını atlayıp daha hızlı ilerlemek istiyor.
- **Not Tutma:** Her birimde Obsidian `.md` (doğrudan indirilebilir dosya olarak), `.png` diyagram ve `.html` testi eksiksiz ve özenli hazırlanacak.

## 6. SONRAKİ OTURUM TALİMATLARI (NEXT SESSION INSTRUCTIONS)
- **Devam Edilecek Tam Konu:** Aşama 1 – Birim 1.5: Temel Bilgisayar Ağları ve Süreçler Arası İletişim (IP, Port, Localhost, Multicast, TCP/UDP — ROS 2 DDS altyapısına hazırlık)
- **En Son Açıklanan Kavram:** Birim 1.4 OOP, `super().__init__()` ve Callback referansı
- **Bir Sonraki Adım:** Birim 1.5 öğretimine (Bölüm 1) başla; ardından Aşama 2 (ROS 2 Temelleri) modülüne geç.
