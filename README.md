# ADEXOS - The Adaptive Exam Optimization System

## 📖 Project Overview (English)
Competitive exams shape the lives of millions but create inequality and stress due to rigid curricula and expensive tutoring[cite: 1]. ADEXOS is an autonomous AI-based educational navigation system designed to solve this problem at its root.  

The system functions like a GPS that calculates a new route for a vehicle stuck in traffic. If a student does not achieve 70% of their daily goals, the AI activates at 11:59 p.m., recalculates the remaining workload (rerouting) without disrupting the student's sleep schedule, and establishes an entirely new achievable itinerary.  

## ✨ Core Features
* **OCR-Powered Microanalysis:** Extracts text and standard mathematical formulas from uploaded photos of unsolved questions to pinpoint specific subtopic weaknesses.  
* **Dynamic Route Planning:** Dynamically generates daily tasks focused on the student's weakest subjects based on heatmap data.  
* **Advisor Approval (Human-in-the-Loop):** AI-generated study plans are sent as "drafts" to a tutor's dashboard for pedagogical oversight and manual editing (override) before reaching the student.  
* **Target-Delta Simulation:** Calculates and visually displays the numerical difference (delta) between the student's current performance and the target university cutoff score using official YÖK Atlas data.  

## 🏗️ System Architecture & Technology Stack
ADEXOS utilizes a robust hybrid architectural approach (N-tier client-server and microservices) to ensure longevity, scalability, and seamless integration.  

> 🖼️ **<img width="1659" height="850" alt="image" src="https://github.com/user-attachments/assets/3a2c197f-09d6-4bf0-943e-983353c675f8" />
**

* **Business Logic Layer:** Built with C# & ASP.NET Core to handle central orchestration and database operations using Entity Framework Core.  
* **AI Microservices Layer:** An independent Python module utilizing FastAPI, TensorFlow, and LangChain handles heavy tasks like dynamic route calculations and NLP-based question tagging.  
* **Data Access Layer:** A highly secure MS SQL Server database where sensitive data is encrypted using AES-256.  
* **Frontend Layer:** Built with React.js to render highly interactive user interfaces.  
* **External Services:** Integrates Google Cloud Vision API for Optical Character Recognition (OCR) and YÖK Atlas API for university admission thresholds.  

## 👥 The Team
**Bandırma Onyedi Eylul University - Department of Computer Engineering** 
**BMI 3223 Software Engineering License Project** 
* **Ahmet Can Dedeağılı (2211504005):** Project Manager, Software Architect, Core UML Designer  
* **Mustafa Can (2211504074):** Requirements Analyst, Database Designer, QA/Testing Lead  
* **Instructor:** Assist. Prof. Erkut ARICAN  

---

## 📖 Proje Özeti (Türkçe)
Milyonlarca öğrencinin hayatını şekillendiren rekabetçi sınavlar, katı müfredatlar ve pahalı eğitim koçluk sistemleri nedeniyle fırsat eşitsizliği ve stres yaratmaktadır[cite: 1]. ADEXOS, bu sorunu kökünden çözmek için tasarlanmış otonom, yapay zeka tabanlı bir eğitim navigasyon sistemidir.  

Sistem, trafikte sıkışan bir araç için yeni rota hesaplayan bir GPS gibi çalışır. Öğrenci günlük hedeflerinin %70'ine ulaşamazsa, yapay zeka saat 23:59'da devreye girer, öğrencinin uyku düzenini bozmadan kalan iş yükünü (rerouting) yeniden hesaplar ve tamamen yeni, ulaşılabilir bir program oluşturur.  

## ✨ Temel Özellikler
* **OCR Destekli Mikro Analiz:** Öğrencilerin çözemedikleri soruların fotoğraflarından metin ve matematiksel formülleri çıkararak spesifik alt konu eksikliklerini tespit eder.  
* **Dinamik Rota Planlama:** Isı haritası (heatmap) verilerine dayanarak, öğrencinin en zayıf olduğu konulara odaklanan günlük görevleri dinamik olarak oluşturur.  
* **Rehber Öğretmen Onayı (Human-in-the-Loop):** Yapay zeka tarafından oluşturulan taslak planlar, doğrudan öğrenciye iletilmeden önce pedagojik denetim ve manuel düzenleme (override) için rehber öğretmenin paneline gönderilir.  
* **Hedef-Delta Simülasyonu:** Resmi YÖK Atlas verilerini kullanarak, öğrencinin mevcut performansı ile hedeflediği üniversitenin taban puanı arasındaki sayısal farkı (delta) hesaplar ve görselleştirir.  

## 🏗️ Sistem Mimarisi ve Teknoloji Yığını
ADEXOS, uzun ömürlülük, ölçeklenebilirlik ve sorunsuz entegrasyon sağlamak için güçlü bir hibrit mimari yaklaşımı (N-katmanlı istemci-sunucu ve mikroservisler) kullanır.  

* **İş Mantığı Katmanı:** Merkezi orkestrasyonu ve Entity Framework Core kullanarak veritabanı işlemlerini yönetmek için C# & ASP.NET Core ile inşa edilmiştir.  
* **Yapay Zeka Mikroservis Katmanı:** Dinamik rota hesaplamaları ve NLP tabanlı soru etiketleme gibi ağır görevleri işleyen, FastAPI, TensorFlow ve LangChain kullanan bağımsız bir Python modülüdür[cite: 1].  
* **Veri Erişim Katmanı:** Hassas verilerin AES-256 kullanılarak şifrelendiği son derece güvenli bir MS SQL Server veritabanıdır.  
* **Arayüz Katmanı:** Yüksek düzeyde etkileşimli kullanıcı arayüzleri oluşturmak için React.js ile geliştirilmiştir.  
* **Dış Servisler:** Optik Karakter Tanıma (OCR) için Google Cloud Vision API ve üniversite taban puanları için YÖK Atlas API entegre edilmiştir.  

## 👥 Ekip
**Bandırma Onyedi Eylül Üniversitesi - Bilgisayar Mühendisliği Bölümü**  
**BMI 3223 Yazılım Mühendisliği Projesi (2025-2026 Bahar Yarıyılı)** 
* **Ahmet Can Dedeağılı (2211504005):** Proje Yöneticisi, Yazılım Mimarı, Core UML Tasarımcısı
* **Mustafa Can (2211504074):** Gereksinim Analisti, Veritabanı Tasarımcısı, QA/Test Lideri 
* **Danışman:** Dr. Öğr. Üyesi Erkut ARICAN
