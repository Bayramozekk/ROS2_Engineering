# 01.05 – Temel Bilgisayar Ağları, Süreçler Arası İletişim (IPC) ve ROS 2 DDS Altyapısı

- **Modül:** Aşama 1 – Teknik Altyapı *(Aşama 1 Son Birimi)*
- **Ortam:** Ubuntu 22.04 LTS • ROS 2 Humble Hawksbill
- **Ön Koşul / Bağlantılı Not:** [[01_04_Python_OOP_and_Callbacks]]
- **Etiketler:** #networking #ipc #dds #tcp-udp #ros2-altyapi

![[01_05_Networking_IPC_and_DDS_Architecture.svg]]

---

## 1. Dağıtık Sistem (Distributed System) ve IPC Nedir?

ROS 2, tek bir dev uygulama (monolitik yapı) değildir; **dağıtık bir sistemdir**. Bir otonom araçta kamera işleme, LiDAR okuma, şerit takibi ve motor kontrolü birbirinden bağımsız ayrı **süreçler (*Process*)** olarak çalışır.

- **IPC (*Inter-Process Communication* – Süreçler Arası İletişim):** Aynı bilgisayar üzerinde çalışan iki farklı programın (örneğin `camera_node` ile `lane_detector_node`) birbiriyle veri paylaşmasıdır.
- **Ağ İletişimi (*Networking*):** Farklı bilgisayarlar arasında (örneğin araç içindeki NVIDIA Jetson ile pist kenarındaki kontrol laptopu arasında) Wi-Fi veya Ethernet üzerinden veri aktarımıdır.

### Hangi Mühendislik Problemini Çözer?
1. **Hata İzolasyonu (*Fault Isolation*):** Kamera düğümü çöktüğünde motor kontrol veya acil fren düğümü bundan etkilenmeden çalışmaya devam eder.
2. **Donanım Dağıtımı:** Ağır yapay zeka modelleri güçlü bir GPU bilgisayarında, düşük seviyeli motor kontrolü başka bir kartta çalışabilir; ROS 2 bunları tek bir sistem gibi birleştirir.
3. **Uzaktan İzleme ve Hata Ayıklama:** Araca kablo bağlamadan, aynı ağdaki kendi laptopundan sensör verilerini canlı izleyebilirsin.

---

## 2. Temel Ağ Kavramları (Adresleme Mantığı)

Ağda bir verinin doğru bilgisayardaki doğru programa ulaşması için 3 temel kavram kullanılır:

| Kavram | Benzetme | Teknik Açıklama | ROS 2 / Ubuntu Örneği |
| :--- | :--- | :--- | :--- |
| **IP Adresi** | Bina Adresi | Ağdaki her cihazı benzersiz şekilde tanımlar. | Wi-Fi kartı (`wlp8s0`): `10.34.17.59` |
| **Localhost (`127.0.0.1`)** | Ev İçi Telefon | Bilgisayarın kendi kendine veri gönderdiği sanal *Loopback* (`lo`) arayüzüdür. İnternet olmadan çalışır. | Aynı bilgisayardaki iki ROS 2 düğümünün haberleşmesi |
| **Port Numarası** | Daire Numarası | Aynı IP'deki (aynı bilgisayardaki) hangi programın veriyi alacağını belirleyen sayı (0–65535). | ROS 2 DDS keşif ve veri portları (`7400+`) |

---

## 3. TCP vs. UDP: Robotikte Neden UDP Tercih Edilir?

Ağ üzerinden veri taşırken iki ana taşıma protokolü kullanılır:

| Özellik | TCP (*Transmission Control Protocol*) | UDP (*User Datagram Protocol*) |
| :--- | :--- | :--- |
| **Bağlantı** | Bağlantı kurar (*3-way handshake*). | Bağlantısızdır (*fire and forget*). |
| **Teslimat Garantisi** | Her paketin ulaştığını onaylatır; kaybolanı tekrar ister. | Onay beklemez; kaybolan paketi tekrar istemez. |
| **Hız ve Gecikme** | Daha yüksek gecikme (kayıp pakette sırayı bekletir). | **Çok düşük gecikme ve yüksek hız.** |
| **Kullanım Alanı** | Web (HTTP/HTTPS), dosya indirme, `git push`. | Canlı video/ses akışı, **LiDAR, Kamera, IMU sensör verisi**. |

### Gerçek Robotik Bağlantısı (KATOT Senaryosu)
Otonom araç 40 km/s hızla ilerlerken kamera saniyede 30 kare gönderir. 12. kare ağda kaybolduğunda TCP gibi durup 12. kareyi tekrar beklemek aracın kör kalmasına yol açar; çünkü o kare artık geçmişte kalmıştır. Robotikte eski kare atılır ve **en güncel 13. kare** anında işlenir. Bu nedenle ROS 2'nin haberleşme katmanı varsayılan olarak **UDP** üzerine kuruludur. *(Kritik kontrol komutları için ileride Aşama 3'te göreceğimiz **QoS – Quality of Service** ayarlarıyla güvenilirlik tekrar eklenebilir.)*

---

## 4. ROS 2'nin Haberleşme Kalbi: DDS ve Multicast

ROS 1'de tüm düğümleri birbirine bağlayan `roscore` adında tek bir merkez sunucu vardı; o çökerse tüm robot dururdu (*Single Point of Failure*). **ROS 2'de merkez yoktur.**

ROS 2, endüstriyel standart olan **DDS (*Data Distribution Service*)** katmanını kullanır:
- **Otomatik Keşif (*Discovery*):** Bir düğüm başlatıldığında ağa **UDP Multicast** (çoklu yayın) ile *"Ben buradayım ve `/scan` konusunu yayınlıyorum"* duyurusu yapar.
- Aynı ağdaki diğer düğümler bu duyuruyu yakalar ve doğrudan uçtan uca (*peer-to-peer*) veri alışverişine başlar.

```text
[lidar_node] ──(UDP Multicast Duyurusu)──▶ Yerel Ağ / Loopback (lo)
                                                    │
[engel_node] ◀──(Otomatik Keşif & Bağlantı)─────────┘
```

---

## 5. ROS 2 Ağ İzolasyon Değişkenleri (`ROS_DOMAIN_ID` & `ROS_LOCALHOST_ONLY`)

Aynı Wi-Fi ağına bağlı birden fazla geliştiricinin düğümleri varsayılan olarak birbirini görür ve veriler birbirine karışır. Bunu kontrol etmek için iki ortam değişkeni kullanılır:

### A. `ROS_DOMAIN_ID` (Sanal Oda Numarası)
- **Değer Aralığı:** `0` ile `101` arası (varsayılan: `0`).
- **Görevi:** Sadece aynı `ROS_DOMAIN_ID` değerine sahip düğümler birbirini keşfedebilir.
- **Kullanımı:**
  ```bash
  export ROS_DOMAIN_ID=42
  ```
  *(Kalıcı yapmak için `~/.bashrc` dosyasının en altına eklenir.)*

### B. `ROS_LOCALHOST_ONLY` (Sadece Kendi Bilgisayarım)
- **Değerleri:** `0` (tüm yerel ağa açık – varsayılan) veya `1` (yalnızca `127.0.0.1` içine kapalı).
- **Görevi:** Atölyede veya kütüphanede tek başına simülasyon yaparken ağdaki diğer ROS 2 sistemlerinden tamamen izole olmanı sağlar.
- **Kullanımı:**
  ```bash
  export ROS_LOCALHOST_ONLY=1
  ```

---

## 6. Temel Ağ Kontrol Komutları (Ubuntu Terminal)

| Komut | Görevi | Parametre / Açıklama |
| :--- | :--- | :--- |
| `ip -brief a` | Ağ arayüzlerini ve IP adreslerini özetler | `lo` (`127.0.0.1`), `wlp8s0` (Wi-Fi), `enp...` (Ethernet) |
| `ping -c 3 127.0.0.1` | Hedefe 3 adet test paketi gönderip gecikmeyi ölçer | `-c 3`: 3 paketten sonra durur (yazılmazsa `Ctrl+C` gerekir) |
| `printenv \| grep -i ros` | Aktif ROS 2 ortam değişkenlerini listeler | `ROS_DOMAIN_ID` ve `ROS_LOCALHOST_ONLY` değerlerini gösterir |
| `ros2 doctor --report` | Ağ arayüzlerini (`MULTICAST` durumu dahil) raporlar | Ağ kaynaklı keşif sorunlarında ilk tanı aracıdır |

---

## 7. Sık Yapılan Hatalar (Pitfalls)

1. **Farklı `ROS_DOMAIN_ID` yüzünden düğümleri görememek:** İki terminalden birinde `ROS_DOMAIN_ID=10`, diğerinde varsayılan (`0`) varsa düğümler birbirini asla görmez.
2. **Atölyede `ROS_LOCALHOST_ONLY=1` unutup gerçek araca bağlanmaya çalışmak:** `1` aktifken bilgisayarın ağdaki Jetson'ı göremez; gerçek araca bağlanırken `0` olmalıdır.
3. **Wi-Fi ağında Multicast'in kapalı olması:** Bazı üniversite/kurum Wi-Fi ağları güvenlik gereği Multicast trafiğini engeller; bu durumda aynı ağdaki iki bilgisayar birbirini göremez (çözüm: kendi atölye router'ı veya telefon hotspot'u kullanmak).
4. **`ping` komutunu `-c` parametresi olmadan çalıştırmak:** Linux'ta `ping` sonsuza kadar devam eder; durdurmak için `Ctrl + C` kullanılmalıdır.

---

## 8. Etkileşimli Tekrar Materyali

- **Konu Tekrar Testi:** [[01_05_Networking_IPC_DDS_Interactive_Quiz.html]]
  *(Obsidian'da bağlantıya sağ tıklayıp **"Varsayılan uygulamada aç"** diyerek tarayıcıda çözebilirsin.)*