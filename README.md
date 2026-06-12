# 🌍 YallaSafar.online (يلا سفر)

<p align="center">
  <img src="assets/logo_premium.png" alt="YallaSafar Logo" width="250" />
</p>

> **Enterprise Multi-Tenant Travel, Logistics & Private Booking Platform**
> 
> *A public repository showcasing the architecture, features, and capabilities of the YallaSafar.online platform.*
> 
> *(هذا المستودع مخصص لاستعراض بنية النظام، المميزات، والتقنيات المستخدمة في منصة يلا سفر)*

---

## 📌 Quick Links / روابط سريعة
* 🇬🇧 [English Documentation](#english-version)
* 🇸🇦 [النسخة العربية (Arabic Version)](#النسخة-العربية)

---

<div id="english-version"></div>

# 🇬🇧 English Version

## 1. Overview
**YallaSafar.online** is a modern, enterprise-grade multi-tenant software-as-a-service (SaaS) platform designed for travel agencies, bus operators, and private transport providers. It streamlines fleet management, trip scheduling, seat booking, and private transfer bidding while providing automated real-time client notifications via WhatsApp.

---

## 2. Platform Architecture
The system is built using a clean, decoupled architecture:
* **Presentation Layer:** A responsive React + TypeScript single-page application (SPA) optimized with Vite.
* **Backend API Layer:** An ASP.NET Core 8.0 Web API implementing Domain-Driven Design (DDD) principles.
* **Infrastructure Layer:** Entity Framework Core interfacing with MS SQL Server for transactional data integrity.
* **Notification Microservice:** A Node.js service using `whatsapp-web.js` to manage session authentication and message queues.

### System Architecture Diagram
```mermaid
graph TD
    Client[React + TypeScript SPA] -->|HTTPS Requests| API[ASP.NET Core 8.0 Web API]
    API -->|Read/Write| DB[(MS SQL Server)]
    API -->|Enqueue Notification| WA[Node.js WhatsApp Service]
    WA -->|Session QR / Send Message| WebWA[WhatsApp Web Protocol]
    WebWA -->|Notification| Phone[Customer Phone]
    
    subgraph Multi-Tenant Routing
        DNS[Custom Tenant Domains] -->|Route| Client
    end
```

---

## 3. Core Modules & Features

### 🏢 Multi-Tenant Engine
* **Isolation:** Strict data isolation per tenant using a database-level Tenant identifier (`TenantId`).
* **Custom Branding:** Each tenant can upload custom logos, select primary colors, write tenant announcements, and run the platform under their custom domain name.
* **Self-Service Subscriptions:** Tenants can request subscription plans (varying durations and feature sets) approved by the Super Admin.

### 🎫 Interactive Booking & Seat Management
* **Dynamic Seat Maps:** Visual representation of bus seat layouts.
* **Real-time Availability:** Visual indicators showing reserved, selected, and available seats to prevent double-booking.
* **Automatic Ticket Generation:** Generates electronic tickets sent automatically to the passenger.

### 🚗 Private Transfers & Bidding System
* **Request Flow:** Customers submit custom private transfer requests (specify origin, destination, vehicle type, and date).
* **Bidding Engine:** Registered transport companies/drivers receive notifications and submit bids (price offers).
* **Client Panel:** Customers can compare bids, view driver ratings, and accept the best offer.

### 💬 Automated WhatsApp Integration
* **Session Manager:** Seamless QR-code login in the terminal/dashboard using `whatsapp-web.js` with local session persistence.
* **Smart Queuing:** Message queue to handle peak load without hitting WhatsApp spam limits.
* **Transactional Messages:** Instant dispatch of booking confirmations, ticket details, driver assignment info, and payment receipts.

### 💳 Digital Wallet System
* **Prepaid Ledger:** Users have dedicated digital wallets to deposit funds.
* **Secure Transactions:** Direct purchase of tickets, subscription renewals, or bidding fees through wallet balance.
* **Audit Trail:** Detailed logs of all top-ups, purchases, and refunds.

### 📊 Analytics & Reporting
* **Tenant Analytics:** Dashboards for bus operators to monitor sales, top routes, seat occupancy rates, and driver performance.
* **Super Admin Panel:** High-level platform metrics, tenant subscription management, billing audits, and global platform configuration.

---

## 4. Visual Showcase

<p align="center">
  <b>Landing & Marketing Page Preview</b><br>
  <img src="assets/landing_hero.png" alt="YallaSafar Landing Page" width="90%" />
</p>

<table width="100%">
  <tr>
    <td width="50%" align="center">
      <b>Luxury Bus Services</b><br>
      <img src="assets/luxury_bus.png" alt="Luxury Bus Services" width="100%"/>
    </td>
    <td width="50%" align="center">
      <b>Private Limousine Fleet</b><br>
      <img src="assets/luxury_limo.png" alt="Private Limousine Fleet" width="100%"/>
    </td>
  </tr>
</table>

---

## 5. Tech Stack Details

| Component | Technology | Description |
| :--- | :--- | :--- |
| **Frontend** | React, TypeScript, Vite, Vanilla CSS | Fast, modern, responsive user interface. |
| **Backend API** | ASP.NET Core 8.0, EF Core | Robust, high-performance RESTful API. |
| **Database** | MS SQL Server | Relational database ensuring strict ACID transactions. |
| **Automation** | Node.js, `whatsapp-web.js` | WhatsApp session management and message queuing. |
| **Security** | JWT (JSON Web Tokens) | Role-Based Access Control (SuperAdmin, Tenant, Customer). |
| **Monitoring** | Prometheus | Real-time application metrics and health checks. |

---

<div id="النسخة-العربية"></div>

# 🇸🇦 النسخة العربية (Arabic Version)

## 1. نظرة عامة على المنصة
**يلا سفر (YallaSafar.online)** هي منصة برمجية متطورة بنظام البرمجيات كخدمة (SaaS) ومتعددة المستأجرين (Multi-Tenant)، مصممة خصيصاً لشركات السياحة، مشغلي الحافلات، ومقدمي خدمات النقل الخاص. تهدف المنصة إلى أتمتة إدارة الأساطيل، جدولة الرحلات، حجز المقاعد، ونظام المزايدات للنقل الخاص، مع توفير إشعارات فورية وتلقائية للعملاء عبر تطبيق واتساب (WhatsApp).

---

## 2. البنية المعمارية للنظام (Architecture)
تم تصميم النظام بنظام طبقات منفصلة لضمان الكفاءة وسهولة الصيانة والتطوير المستقبلي:
* **طبقة الواجهات (Presentation Layer):** تطبيق تفاعلي بصفحة واحدة (SPA) مبني باستخدام React + TypeScript ومحفّز بواسطة Vite لتوفير تجربة مستخدم سريعة وسلسة.
* **طبقة الخلفية والـ API:** واجهة برمجة تطبيقات مبنية بـ ASP.NET Core 8.0 تتبع مبادئ التصميم الموجه بالدومين (DDD).
* **طبقة البيانات (Infrastructure Layer):** ربط متكامل بين Entity Framework Core وقاعدة بيانات MS SQL Server لضمان دقة العمليات المالية والبيانات.
* **خدمة الواتساب المصغرة (Notification Service):** خدمة مبنية بلغة Node.js تستخدم مكتبة `whatsapp-web.js` لإدارة الجلسات وقوائم إرسال الرسائل.

### مخطط البنية المعمارية
```mermaid
graph TD
    Client[React + TypeScript SPA] -->|طلبات HTTPS| API[ASP.NET Core 8.0 Web API]
    API -->|قراءة / كتابة| DB[(MS SQL Server)]
    API -->|إضافة لقائمة الإرسال| WA[خدمة الواتساب Node.js]
    WA -->|QR Code / إرسال| WebWA[بروتوكول واتساب ويب]
    WebWA -->|إشعارات| Phone[هاتف العميل]
    
    subgraph توجيه المستأجرين
        DNS[النطاقات الخاصة بالشركات] -->|توجيه| Client
    end
```

---

## 3. الأنظمة الفرعية والمميزات بالتفصيل

### 🏢 محرك تعدد المستأجرين (Multi-Tenant Engine)
* **عزل البيانات:** عزل كامل وتام لبيانات كل شركة على مستوى قاعدة البيانات باستخدام معرف المستأجر (`TenantId`).
* **تخصيص الهوية البصرية:** يمكن لكل شركة رفع شعارها الخاص، واختيار الألوان المناسبة لموقعها، ونشر إعلانات خاصة بها، وتشغيل المنصة بالكامل تحت النطاق الخاص بها (Custom Domain).
* **الاشتراكات الذاتية:** نظام يتيح للشركات تقديم طلبات اشتراك بباقات مختلفة للحصول على صلاحيات تشغيلية، وتتم الموافقة عليها من قبل المسؤول العام (Super Admin).

### 🎫 إدارة الرحلات وحجز المقاعد التفاعلي (Booking & Seat Map)
* **خرائط المقاعد الديناميكية:** تمثيل مرئي تفاعلي لتوزيع المقاعد داخل الحافلة حسب نوعها وحجمها.
* **تحديثات لحظية:** مؤشرات بصرية فورية توضح حالة كل مقعد (متاح، محجوز، قيد الاختيار) لمنع تداخل الحجوزات.
* **إصدار التذاكر التلقائي:** توليد تذاكر إلكترونية تحتوي على تفاصيل الرحلة وإرسالها مباشرة للعميل.

### 🚗 نظام المزايدات للنقل الخاص (Private Transfers & Bidding)
* **تقديم الطلبات:** يستطيع العميل طلب رحلة خاصة مخصصة (تحديد مكان الانطلاق، الوجهة، نوع السيارة المطلوب، والتاريخ).
* **محرك المزايدة:** تتلقى الشركات والسائقون إشعارات بالطلب، ويقومون بتقديم عروض أسعار تنافسية.
* **لوحة المقارنة:** يستطيع العميل استعراض كافة العروض المقدمة، وتقييم الشركات، واختيار العرض الأنسب له وتأكيده.

### 💬 الربط التلقائي والذكي مع واتساب (WhatsApp Integration)
* **إدارة الجلسات السلسة:** تسجيل الدخول بمسح الـ QR Code مباشرة من لوحة التحكم، مع حفظ الجلسة محلياً لضمان عدم انقطاع الخدمة.
* **جدولة الرسائل وطوابير الإرسال:** نظام ذكي يعالج الرسائل على دفعات لمنع حظر الأرقام من شركة واتساب.
* **الرسائل التشغيلية الفورية:** إرسال تأكيدات الحجز، وتفاصيل التذاكر، ومعلومات السائق، وفواتير الشحن والدفع فور حدوثها.

### 💳 نظام المحفظة الرقمية (Digital Wallet System)
* **حسابات مالية مسبقة الدفع:** توفير محفظة رقمية لكل مستخدم لشحن الرصيد.
* **دفع آمن وسريع:** إمكانية حجز التذاكر وتجديد اشتراكات الشركات مباشرة من رصيد المحفظة.
* **سجل تدقيق مالي:** كشف حساب تفصيلي يوضح عمليات الشحن، الخصم، والاسترجاع لضمان الشفافية.

### 📊 لوحات التحليل والتقارير (Analytics & Dashboards)
* **تحليلات الشركات:** لوحة ذكية لمدراء الشركات لمراقبة المبيعات، ومعدلات إشغال المقاعد، والرحلات الأكثر طلباً، وتقييمات السائقين.
* **لوحة المشرف العام (Super Admin):** إحصائيات عامة للمنصة، وإدارة اشتراكات الشركات، ومراقبة العمليات المالية، والتحكم بالإعدادات العامة.

---

## 4. معرض الصور والواجهات

<p align="center">
  <b>معاينة الصفحة الرئيسية والتسويقية للمنصة</b><br>
  <img src="assets/landing_hero.png" alt="الصفحة الرئيسية ليلا سفر" width="90%" />
</p>

<table width="100%">
  <tr>
    <td width="50%" align="center">
      <b>خدمات الحافلات الفاخرة</b><br>
      <img src="assets/luxury_bus.png" alt="حافلات فاخرة" width="100%"/>
    </td>
    <td width="50%" align="center">
      <b>أسطول الليموزين والنقل الخاص</b><br>
      <img src="assets/luxury_limo.png" alt="ليموزين فاخر" width="100%"/>
    </td>
  </tr>
</table>

---

## 5. تفاصيل التقنيات المستخدمة

| المكون | التقنية | الوصف |
| :--- | :--- | :--- |
| **الواجهة الأمامية** | React, TypeScript, Vite, Vanilla CSS | واجهة مستخدم سريعة، متجاوبة، وذات تصميم عصري. |
| **الخلفية والـ API** | ASP.NET Core 8.0, EF Core | واجهات برمجية RESTful عالية الأداء والأمان. |
| **قاعدة البيانات** | MS SQL Server | قاعدة بيانات علائقية تضمن سلامة الحسابات والعمليات. |
| **الأتمتة والربط** | Node.js, `whatsapp-web.js` | إدارة جلسات واتساب ومعالجة طوابير الرسائل. |
| **الحماية والأمان** | JWT (JSON Web Tokens) | نظام صلاحيات متكامل (مسؤول عام، شركة، عميل). |
| **المراقبة** | Prometheus | مراقبة حية لأداء السيرفرات وصحة النظام. |
