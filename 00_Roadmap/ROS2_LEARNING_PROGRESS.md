
# ROS 2 Engineering Learning Progress

- **Son Güncelleme Tarihi:** 2026-11-28
- **Oturum Numarası:** 04 (Birim 1.3 Tamamlandı)
- **Mevcut Modül ve Konu:** Aşama 1 – Birim 1.3 Tamamlandı (Birim 1.4'e geçiş bekleniyor)
- **Genel Eğitim İlerlemesi:** %15 (Aşama 1: 3/5 birim tamamlandı)
- **Sonraki Oturum Etkinliği:** Aşama 1 – Birim 1.4 (ROS 2 İçin Python: OOP, Miras Alma, `super()` ve Callback Mantığı)

---

## 1. Öğrenci Profili (Student Profile)
- **Bölüm / Seviye:** Yazılım Mühendisliği 1. sınıf
- **Donanım:** Lenovo LOQ 15IRX9 (Intel Core i7-13650HX, NVIDIA RTX 3050 6GB)
- **İşletim Sistemi:** Ubuntu 22.04.5 LTS (`jammy`)
- **ROS 2 Ortamı:** ROS 2 Humble Hawksbill (`ros2 doctor`: All 5 checks passed), `colcon` kurulu
- **Geliştirme Araçları:** Python 3.10.12, Git 2.34.1, VS Code, Obsidian (Vault: `~/ROS2_Engineering`, GitHub'a bağlı)
- **Mevcut Bilgi Düzeyi:**
  - Python: Orta seviye (Sıradaki birim: 1.4 – ROS 2 odaklı OOP & Callback pekiştirmesi)
  - Linux / Terminal: Dosya sistemi, navigasyon, ortam değişkenleri, izinler (`rwx`/`chmod`) ve `apt` tamamlandı
  - Git / GitHub: Temel 4 bölge akışı, `.gitignore`, uzak depo bağlantısı ve push/pull pratiği tamamlandı
  - ROS 2: Sıfırdan sistematik olarak başlanıyor
  - Simülasyon: Bilgi yok (Aşama 4'te ele alınacak)
- **Nihai Hedef:** ROS 2 mimarisini derinlemesine kavrayıp bağımsız robotik yazılım geliştirebilmek; KATOT insansız araç geliştirme ekibinde etkin rol almak.

## 2. Müfredat İlerlemesi (Curriculum Progress)
- **Tamamlanan Modüller / Birimler:**
  - Aşama 1 – Birim 1.1: [[01_01_Linux_Filesystem_and_Environment]]
  - Aşama 1 – Birim 1.2: [[01_02_Linux_Permissions_and_APT]]
  - Aşama 1 – Birim 1.3: [[01_03_Git_GitHub_and_Backup]]
- **Üzerinde Çalışılan Konu:** Birim 1.4'e geçiş onayı bekleniyor
- **Henüz Başlanmamış Birimler:** Birim 1.4, 1.5 • Aşama 2, 3, 4, 5
- **Tekrar Çizelgesi (Spaced Repetition):**
  - `[[01_01_Linux_Filesystem_and_Environment]]` → 1. tekrar yapıldı (2026-11-28) • 2. tekrar: 2026-12-05
  - `[[01_02_Linux_Permissions_and_APT]]` → 1. tekrar yapıldı (2026-11-28) • 2. tekrar: 2026-12-05 (Özellikle `/dev/ttyUSB0` + `dialout` grubu, ROS 2 düğümünde `sudo` kullanmama)
  - `[[01_03_Git_GitHub_and_Backup]]` → 1. tekrar: 2026-12-02 (`Staging Area` seçiciliği, `rejected` → `git pull` → Merge Conflict sırası)

## 3. Bilgi ve Yeterlilik Değerlendirmesi (Knowledge Assessment)
- **İyi Anlaşılan Kavramlar:** Linux temel komutlar, `~/.bashrc`, Underlay/Overlay, `rwx` sayısal izinler, `chmod`, `apt`, Git 4 bölge akışı, `.gitignore` (`build/`, `install/`, `log/` vs `src/`), GitHub uzak depo kurulumu ve `push`.
- **Kısmen Anlaşılan Kavramlar:** `Staging Area` seçiciliğinin `git add` adımında gerçekleşmesi, `~` kısayolunun tam olarak `/home/<kullanici>` olması.
- **Zorlanılan Konular / Tekrarlanan Hatalar:** Seri port izin hatasında (`/dev/ttyUSB0`) `sudo` ile çalıştırmak yerine `dialout` grubuna ekleme yaklaşımı.

## 4. Uygulamalı Deneyim (Practical Experience)
- **Tamamlanan Alıştırmalar:** Obsidian arşiv kurulumu, `~/.bashrc` incelemesi, `chmod +x` pratiği, `apt search`, `~/ROS2_Engineering` yerel Git kurulumu, `.gitignore` yapılandırması ve GitHub (`Bayramozekk/ROS2_Engineering`) ilk ve ikinci push işlemleri, Birim 1.1–1.3 HTML testleri ve Active Recall değerlendirmeleri.
- **Tamamlanan Projeler:** Yok
- **Öğrenilen Komutlar ve Araçlar:** Birim 1.1 & 1.2 komutları + `git config`, `git init`, `git status`, `git add`, `git commit`, `git log --oneline`, `git branch -M main`, `git remote add`, `git push`, `git pull`.
- **Karşılaşılan Sorunlar ve Çözümleri:** GitHub'da boş depo oluşturarak ilk push çakışması önlendi; `.obsidian/workspace.json` `.gitignore` ile hariç tutuldu.

## 5. Öğrenme Tercihleri (Learning Preferences)
- **Öğretim Yöntemi:** Scaffolding, Sokratik sorular, Active Recall, Feynman Tekniği, Debugging-Based Learning.
- **Not Tutma:** Bölüm 1 (Öğretim) ve Bölüm 2 (Ders Notları) ayrı ilerleyecek; her derste Obsidian klasör/dosya yerleşimi, PNG diyagram, HTML testi ve `[[...]]` bağlantıları açıkça verilecek.
- **Detay Seviyesi:** Hızdan önce kavrayış; teknik terimlerin İngilizce + Türkçe açıklaması.

## 6. SONRAKİ OTURUM TALİMATLARI (NEXT SESSION INSTRUCTIONS)
- **Devam Edilecek Tam Konu:** Aşama 1 – Birim 1.4: ROS 2 İçin Python (OOP, Sınıf Miras Alma, `super().__init__()` ve Callback / Olay Güdümlü Programlama Mantığı)
- **En Son Açıklanan Kavram:** Birim 1.3 Active Recall ve Birim 1.1–1.2 aralıklı tekrar düzeltmeleri
- **En Son Tamamlanan Alıştırma:** Birim 1.3 Active Recall & Feynman kontrolü
- **Tamamlanmamış Alıştırmalar:** Yok
- **Bir Sonraki Adım:** Birim 1.4 öğretimine (Bölüm 1) başla.
- **Tekrar Edilmemesi Gerekenler:** Temel Git kurulumu, dosya izinleri temel hesapları ve token güvenliği konusu.