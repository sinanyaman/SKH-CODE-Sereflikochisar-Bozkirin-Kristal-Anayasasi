# 02_Lojistik_Protokolü (The Logistics Protocol)

> **"Teker dönmezse, sistem işlemez."**

Bu modül, Şereflikoçhisar'ın dünya üzerindeki veri akışını (Routing) nasıl yönettiğini analiz eder. E-90 karayolu, sadece asfalt değil, bir "Packet Switching Network"tür.

## 🚛 Ağır Vasıta Routing (Heavy Load Routing)
Fiber kablolar ışık hızında veri taşır ama bir tır dolusu karpuzun "Bandwidth"i (Bant Genişliği) hiçbir fiber kabloda yoktur.
*   **Jumbo Frames:** Bizim veri paketlerimiz (Tırlar), standart MTU boyutlarından (Binek Araç) çok daha büyüktür. Tek seferde devasa veriyi taşırız.
*   **Dinamik Rota Optimizasyonu:** Bir kamyoncu, E-90 tıkalıysa, köy yollarından (Side-channel) kaçarak o yükü yine de zamanında yetiştirir. Google Maps'in bilmediği yolları, bizim protokolümüz bilir.

## ☕ Mola Yönetimi (Latency Management)
Sürekli akış, sistemi yorar. "Çay Molası", sistemin "Buffer"ını boşaltmak ve motoru soğutmak için kritik bir süreçtir.
*   **Handshake Protocol:** İki kamyoncunun yolda karşılaşıp selektör yapması, bir "TCP Handshake"tir. Kısadır, nettir: "Yol açık mı?", "Açık kirvem."

## 🛣️ Load Balancing (Yük Dengeleme)
Şereflikoçhisar rampasında sol şeridi tıkayan ağır vasıta, "Throttling" (Hız Kesme) yapar. Hızlı giden (binek araç) sağdan kaçar. Bu, donanımsal bir trafik şekillendirmedir (Traffic Shaping).
