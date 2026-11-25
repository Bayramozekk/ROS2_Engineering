
# ROS 2 Engineering Learning Progress

- **Son Güncelleme Tarihi:** 2026-11-25
- **Oturum Numarası:** 03 (Birim 1.2 Tamamlandı)
- **Mevcut Modül ve Konu:** Aşama 1 – Birim 1.2 Tamamlandı (Birim 1.3'e geçiş bekleniyor)
- **Genel Eğitim İlerlemesi:** %10 (Aşama 1: 2/5 birim tamamlandı)
- **Sonraki Oturum Etkinliği:** Aşama 1 – Birim 1.3 (Git, GitHub ve Obsidian Yedekleme Akışı)

---

## 1. Öğrenci Profili (Student Profile)
- **Bölüm / Seviye:** Yazılım Mühendisliği 1. sınıf
- **Donanım:** Lenovo LOQ 15IRX9 (Intel Core i7-13650HX, NVIDIA RTX 3050 6GB)
- **İşletim Sistemi:** Ubuntu 22.04.5 LTS (`jammy`)
- **ROS 2 Ortamı:** ROS 2 Humble Hawksbill (`ros2 doctor`: All 5 checks passed), `colcon` kurulu
- **Geliştirme Araçları:** Python 3.10.12, Git 2.34.1, VS Code, Obsidian (Vault: `~/ROS2_Engineering`)
- **Mevcut Bilgi Düzeyi:**
  - Python: Orta seviye
  - Linux / Terminal: Temel dosya sistemi, navigasyon, ortam değişkenleri, dosya izinleri (`rwx`/`chmod`) ve paket yönetimi (`apt`) tamamlandı
  - Git / GitHub: Çok sığ (Sıradaki birim: 1.3)
  - ROS 2: Sıfırdan sistematik olarak başlanıyor
  - Simülasyon: Bilgi yok (Aşama 4'te ele alınacak)
- **Nihai Hedef:** ROS 2 mimarisini derinlemesine kavrayıp bağımsız robotik yazılım geliştirebilmek; KATOT insansız araç geliştirme ekibinde etkin rol almak.

## 2. Müfredat İlerlemesi (Curriculum Progress)
- **Tamamlanan Modüller / Birimler:**
  - Aşama 1 – Birim 1.1: [[01_01_Linux_Filesystem_and_Environment]]
  - Aşama 1 – Birim 1.2: [[01_02_Linux_Permissions_and_APT]]
- **Üzerinde Çalışılan Konu:** Birim 1.3'e geçiş onayı bekleniyor
- **Henüz Başlanmamış Birimler:** Birim 1.3, 1.4, 1.5 • Aşama 2, 3, 4, 5
- **Tekrar Çizelgesi (Spaced Repetition):**
  - `[[01_01_Linux_Filesystem_and_Environment]]` → İlk tekrar: 2026-11-27 (`source` tanımı, `/` vs `~`, `/dev` vs `/bin`)
  - `[[01_02_Linux_Permissions_and_APT]]` → İlk tekrar: 2026-11-28 (`/dev/ttyUSB0` + `dialout` grubu, `apt update` kapsamı, `root` sahipliği)

## 3. Bilgi ve Yeterlilik Değerlendirmesi (Knowledge Assessment)
- **İyi Anlaşılan Kavramlar:** Gizli dosyalar (`.` ve `ls -la`), `rm` kalıcı silme, `~/.bashrc`, Underlay/Overlay mantığı, göreli yol zincirleme (`cd ../...`), `rwx` sayısal izin hesabı (`754`/`755`), `chmod +x` sembolik kullanımı, mutlak/göreli yol hatası (`/dosya` vs `./dosya`), `apt search` (`sudo` gerekmez).
- **Kısmen Anlaşılan Kavramlar:** `apt update` komutunun tüm depo kataloğunu güncellemesi, `sudo` sonrası dosya sahipliğinin `root` kullanıcısına geçmesi.
- **Zorlanılan Konular / Tekrarlanan Hatalar:** `/dev/ttyUSB0` seri port izin hatasında `execute` izni yerine `dialout` grubu ve `r/w` izni gerektiğinin karıştırılması.

## 4. Uygulamalı Deneyim (Practical Experience)
- **Tamamlanan Alıştırmalar:** Obsidian `ROS2_Engineering` arşiv kurulumu, `~/.bashrc` incelemesi, `test_node.py` üzerinde `Permission denied` → `chmod +x` pratiği, `apt search ros-humble-turtlesim`, Birim 1.1 ve 1.2 etkileşimli HTML testleri ve Active Recall değerlendirmeleri.
- **Tamamlanan Projeler:** Yok
- **Öğrenilen Komutlar ve Araçlar:** `lsb_release -a`, `printenv | grep -i ros`, `ros2 doctor`, `pwd`, `ls`, `ls -l`, `ls -la`, `cd`, `mkdir`, `tail -n`, `source`, `chmod`, `sudo`, `apt update`, `apt upgrade`, `apt search`, `apt install`, `apt remove`.
- **Karşılaşılan Sorunlar ve Çözümleri:** `chmod +x /test_node.py` komutunda nokta eksikliği nedeniyle `No such file or directory` hatası alındı; mutlak yol (`/`) vs göreli yol (`./`) farkı canlı olarak çözüldü.

## 5. Öğrenme Tercihleri (Learning Preferences)
- **Öğretim Yöntemi:** Scaffolding, Sokratik sorular, Active Recall, Feynman Tekniği, Debugging-Based Learning.
- **Not Tutma:** Bölüm 1 (Öğretim) ve Bölüm 2 (Ders Notları) ayrı ilerleyecek; her derste Obsidian klasör/dosya yerleşimi, PNG diyagram, HTML testi ve `[[...]]` bağlantıları açıkça verilecek.
- **Detay Seviyesi:** Hızdan önce kavrayış; teknik terimlerin İngilizce + Türkçe açıklaması.

## 6. SONRAKİ OTURUM TALİMATLARI (NEXT SESSION INSTRUCTIONS)
- **Devam Edilecek Tam Konu:** Aşama 1 – Birim 1.3: Git, GitHub ve Obsidian Yedekleme Akışı (Private Repo, `.gitignore`, güvenli senkronizasyon)
- **En Son Açıklanan Kavram:** Birim 1.2 Active Recall düzeltmeleri (`/dev/ttyUSB0` + `dialout`, `sudo` sahiplik mantığı)
- **En Son Tamamlanan Alıştırma:** Birim 1.2 Active Recall & Feynman kontrolü
- **Tamamlanmamış Alıştırmalar:** Yok
- **Bir Sonraki Adım:** Birim 1.3 öğretimine (Bölüm 1) başla.
- **Tekrar Edilmemesi Gerekenler:** Temel terminal navigasyonu, dosya izinleri ve `apt` temel komutları.