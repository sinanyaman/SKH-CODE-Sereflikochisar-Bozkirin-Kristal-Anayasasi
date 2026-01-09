# 04_Ankara_Gateway (The Capital Gateway)

> **"Burası dingonun ahırı değil, Ankara'nın kapısıdır."**

Bu modül, Şereflikoçhisar'ın jeostratejik konumu gereği üstlendiği "Firewall" görevini anlatır. Ankara'ya güneyden gelen her tehdit, önce burada filtrelenir.

## 🏰 Deep Packet Inspection (Derin Paket İnceleme)
Bir yabancı şehre girdiğinde, oturuşundan kalkışından kim olduğu anlaşılır.
*   **Behavioral Analysis:** Biz virüs imzasına (signature) bakmayız. Davranışa bakarız. Eğer bir paket (veri), halden anlamıyorsa, selam vermeyi bilmiyorsa (Handshake hatası), o paket "Malicious" (Kötü Niyetli) olarak işaretlenir ve sınırdan içeri sokulmaz.

## 🛑 Rate Limiting (Hız Sınırlama)
Herkes elini kolunu sallayarak geçemez.
*   **Throttling:** Aşırı istek (Request Flood) gönderen IP adresleri, "Çay İçmeye Davet Edilir" (Tarpit). Saldırgan, sistemi yavaşlatmaya çalışırken, aslında kendisi yavaşlar ve Şereflikoçhisar'ın sakinliğinde kaybolur.

## 🛡️ The Great Steppe Firewall
Çin Seddi (Great Firewall of China) insan yapısıdır, aşılabilir. Bozkır Ayazı (Great Steppe Firewall) doğaldır, aşılamaz.
