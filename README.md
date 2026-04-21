# Kodluyoruz OOP - Üniversite Yönetim Sistemi UML Diyagramı

Bu proje, **Kodluyoruz OOP eğitimi** kapsamında verilen *Üniversite Yönetim Sistemi* ödevine ait **UML Class Diagram** çalışmasını içermektedir.

---

<img width="921" height="854" alt="Ekran Resmi 2026-04-21 ÖS 5 21 37" src="https://github.com/user-attachments/assets/8256dc59-f132-4107-9292-fe895a585e14" />

https://lucid.app/lucidchart/24206c13-69a3-407a-8581-a055f6ce9253/edit?viewport_loc=-155%2C-193%2C2177%2C1375%2C0_0&invitationId=inv_528007ab-8c14-449e-9942-cafea8bf44a2


## 📌 Amaç

Bu diyagramın amacı:

* Nesne Tabanlı Programlama (OOP) mantığını kavramak
* Sınıflar arasındaki ilişkileri modellemek
* Gerçek bir sistemi UML ile temsil edebilmek

---

## 🧱 Kullanılan Sınıflar

Diyagramda aşağıdaki temel sınıflar yer almaktadır:

* **Üniversite**
* **Sınıflık**
* **Departman**
* **Ofis**
* **Çalışan**

  * **Profesör**
  * **Memur**

---

## 🔗 Sınıflar Arası İlişkiler

### 1. Üniversite İlişkileri

* Bir **Üniversite**, birden fazla **Sınıflık** içerir
  → `1 - *`

* Bir **Üniversite**, birden fazla **Departman** içerir
  → `1 - *`

* Bir **Üniversite**, birden fazla **Ofis** içerir
  → `1 - *`

* Bir **Üniversite**, birden fazla **Çalışan** içerir
  → `1 - *`

---

### 2. Departman - Ofis İlişkisi

* Bir **Departman**, birden fazla **Ofis** içerir
  → `1 - *`

📌 Bu, ofislerin departmanlara bağlı olduğunu gösterir.

---

### 3. Çalışan - Ofis İlişkisi

* Bir **Çalışan**, yalnızca **1 Ofiste** çalışır
* Bir **Ofiste**, birden fazla **Çalışan** bulunabilir

→ `* - 1`

---

### 4. Kalıtım (Inheritance)

* **Profesör**, bir **Çalışan’dır**
* **Memur**, bir **Çalışan’dır**

UML gösterimi:

```
Profesör ─────▷ Çalışan  
Memur   ─────▷ Çalışan
```

---

## 📊 UML Diyagramı

Aşağıda sistemin UML Class Diagramı yer almaktadır:

![UML Diagram](./uml.png)

---

## 🧠 Notlar

* UML diyagramında sadece sınıflar ve ilişkiler gösterilmiştir.
* Özellikler (attributes) ve davranışlar (methods) dahil edilmemiştir.
* İlişkilerde kullanılan `1` ve `*` ifadeleri çokluk (multiplicity) belirtir.

---

## 🚀 Sonuç

Bu çalışma ile:

* OOP temel kavramları (inheritance, association) uygulanmış
* UML Class Diagram kullanımı pekiştirilmiş
* Gerçek dünya modeli yazılım sistemine dönüştürülmüştür

---

✍️ **Yiğit İrfan Turan**
Kodluyoruz & Patika.dev OOP Eğitimi
