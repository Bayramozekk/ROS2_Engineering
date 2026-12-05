# 01.04 – ROS 2 İçin Python: OOP, Miras Alma (`super`) ve Callback Mantığı

- **Modül:** Aşama 1 – Teknik Altyapı
- **Ortam:** Python 3.10 • ROS 2 Humble Hawksbill
- **Ön Koşul / Bağlantılı Not:** [[01_03_Git_GitHub_and_Backup]]
- **Etiketler:** #python #oop #callback #event-driven #ros2-altyapi

![[01_04_Python_OOP_and_Callbacks_for_ROS2.png]]

---

## 1. ROS 2 Düğümleri Neden OOP ve Callback Kullanır?

Klasik Python programları yukarıdan aşağıya sırayla çalışır ve biter. Oysa otonom bir araçta çalışan ROS 2 yazılımı hiç durmaz; aynı anda zamanlayıcıları, LiDAR taramalarını, kamera karelerini ve acil fren komutlarını **birbirini kilitlemeden (non-blocking)** yönetmek zorundadır.

Bu mimariyi ayakta tutan 3 temel yapı vardır:

1. **OOP (Object-Oriented Programming – Nesne Yönelimli Programlama):** Her düğümü kendi verisine (`self.hiz`, `self.engel_var`) ve kendi davranışına sahip izole bir sınıf (*class*) olarak tasarlar. Birden fazla sensör aynı projede çalışırken global değişken karmaşasını önler.
2. **Inheritance (Miras Alma) ve `super().__init__()`:** ROS 2'nin hazır `Node` sınıfındaki haberleşme, zamanlayıcı ve loglama yeteneklerini sıfırdan yazmak yerine devralır.
3. **Callback (Geri Çağırma) & Olay Güdümlü (Event-Driven) Akış:** Programı `while True` ve `time.sleep()` ile dondurmak yerine, yalnızca bir olay gerçekleştiğinde (yeni veri geldiğinde veya süre dolduğunda) ilgili fonksiyonun otomatik çağrılmasını sağlar.

---

## 2. Miras Alma (Inheritance) ve `super().__init__()`

ROS 2 Humble'da Python ile yazılan standart bir düğüm iskeleti aşağıdaki gibidir:

```python
class SensorNode(Node):
    def __init__(self):
        super().__init__('sensor_node')
        self.sayac = 0
        self.create_timer(0.5, self.timer_callback)

    def timer_callback(self):
        self.sayac += 1
        self.get_logger().info(f'Ölçüm #{self.sayac}')
```

### Satır Satır Mantık
- **`class SensorNode(Node):`** → `SensorNode` sınıfı, ROS 2'nin temel `Node` sınıfından miras alır. Böylece `create_publisher()`, `create_subscription()`, `create_timer()` ve `get_logger()` gibi tüm hazır metotları otomatik kazanır.
- **`def __init__(self):`** → Sınıftan bir nesne üretildiği anda çalışan kurucu metottur (*constructor*). Düğümün başlangıç ayarları burada yapılır.
- **`super().__init__('sensor_node')`** → Üst sınıfın (`Node`) kurucu metodunu çalıştırır ve düğümü ROS 2 ağına `'sensor_node'` adıyla kaydeder. **Bu satır unutulursa üst sınıf başlatılmaz ve `AttributeError` oluşur.**
- **`self`** → O sınıftan üretilen nesnenin kendisini temsil eder. `self.sayac` gibi değişkenler düğümün durumunu (*state*) hafızada tutar.
- **`if __name__ == '__main__':`** → Dosya doğrudan çalıştırıldığında başlangıç kodunun çalışmasını, başka bir dosyadan `import` edildiğinde ise yanlışlıkla otomatik çalışmamasını sağlar.

---

## 3. Callback (Geri Çağırma) ve Olay Döngüsü (`spin`)

- **Callback Fonksiyonu:** Başka bir fonksiyona parametre olarak verilen ve zamanı geldiğinde sistem tarafından otomatik çağrılan fonksiyondur.
- **Olay Döngüsü (`rclpy.spin`):** Düğümü canlı tutar, gelen sensör mesajlarını ve zamanlayıcıları dinler; bir olay tetiklendiğinde ilgili callback fonksiyonunu çalıştırır.

### Blocking vs. Non-Blocking Karşılaştırması

| Yaklaşım | Çalışma Mantığı | Robotik Sistemdeki Etkisi |
| :--- | :--- | :--- |
| **`while True` + `time.sleep(2)`** *(Blocking)* | İşlemci 2 saniye boyunca bekler, başka hiçbir işlem yapmaz. | **Tehlikeli:** Uyku süresince gelen engel veya acil fren sinyalleri işlenemez. |
| **`create_timer` + `Callback`** *(Non-Blocking)* | Olay döngüsü tüm sensör ve zamanlayıcıları eşzamanlı dinler. | **Doğru:** Sistem kilitlenmez; acil durumlara milisaniyeler içinde tepki verir. |

### Kritik Fark: `self.oku` vs. `self.oku()`

| Yazım Şekli | Python Ne Yapar? | Sonuç |
| :--- | :--- | :--- |
| `self.create_timer(0.5, self.oku)` | Fonksiyonun **adresini (referansını)** teslim eder. | **DOĞRU:** Her 0.5 saniyede bir ROS 2 tarafından otomatik çağrılır. |
| `self.create_timer(0.5, self.oku())` | Fonksiyonu **hemen şimdi 1 kez çalıştırır** ve dönüş değerini (`None`) teslim eder. | **HATALI:** Zamanlayıcı periyodik çalışmaz veya hata verir. |

---

## 4. Saf Python ile ROS 2 Düğüm Simülasyonu (Tam Örnek)

```python
import time


class BaseNode:
    def __init__(self, node_name):
        self.node_name = node_name
        self._timers = []
        print(f"[SİSTEM] '{self.node_name}' düğümü başlatıldı.")

    def create_timer(self, period_sec, callback_func):
        self._timers.append((period_sec, callback_func))

    def spin_demo(self, repeat=3):
        for _ in range(repeat):
            for period, callback in self._timers:
                time.sleep(period)
                callback()


class SpeedMonitorNode(BaseNode):
    def __init__(self):
        super().__init__('speed_monitor_node')
        self.sayac = 0
        self.create_timer(1.0, self.timer_callback)  # Parantezsiz!

    def timer_callback(self):
        self.sayac += 1
        print(f"[{self.node_name}] Ölçüm #{self.sayac}: Araç hızı normal.")


if __name__ == '__main__':
    node = SpeedMonitorNode()
    node.spin_demo(repeat=3)
```

---

## 5. Sık Yapılan Hatalar (Pitfalls)

1. **Callback verirken parantez koymak:** `self.timer_callback()` yerine mutlaka parantezsiz `self.timer_callback` yazılmalıdır.
2. **`super().__init__('dugum_adi')` satırını unutmak:** Üst sınıf başlatılmadığı için `create_timer`, `create_publisher` veya `get_logger` çağrılarında `AttributeError` alınır.
3. **Callback içinde uzun `time.sleep()` kullanmak:** Olay döngüsünü (`spin`) bloklayarak diğer sensör verilerinin gecikmesine yol açar.
4. **Sınıf içi değişkenlerde `self.` kullanmamak:** `sayac = 0` yerel değişken olur ve `__init__` bitince kaybolur; düğüm boyunca saklanacak veriler `self.sayac = 0` şeklinde tanımlanmalıdır.

---

## 6. Etkileşimli Tekrar Materyali

- **Konu Tekrar Testi:** [[01_04_Python_OOP_Callbacks_Interactive_Quiz.html]]
  *(Not: Obsidian'da HTML testini tarayıcıda açmak için bağlantıya sağ tıklayıp **"Varsayılan uygulamada aç"** seçeneğine tıkla.)*
