# Teknik Analiz ve Tasarım Dokümanı
**Proje:** IT Service Management (Ticket) Yönetim Uygulaması 
**Tarih:** 8 Mart 2026
**Geliştirici Grubu:** Toyota Projeleri

---

## 1. Proje Özeti ve Amacı
Bu proje üniversite öğrencilerinin geliştirmesi beklenen, kurum içi IT (Bilgi Teknolojileri) destek taleplerinin (ticket) merkezi bir noktada toplanmasını, Service Level Agreement (SLA) kuralları çerçevesinde yönetilmesini ve çözüm süreçlerinin raporlanabilmesini sağlayan uçtan uca full-stack bir yazılım uygulamasıdır. "Ticket" uygulaması modern web/mobil teknolojileri ve container (konteyner) altyapısı kullanılarak ölçeklenebilir bir mimaride tasarlanmıştır.

## 2. Genel Mimari ve Teknoloji Yığını

Uygulamalar tamamen konteyner tabanlı (Container-based) bir mimari üzerinde geliştirilmiş olup Docker Compose ile orkestre edilmektedir.

### 2.1 Backend Yığını
* **Programlama Dili:** Java 17
* **Framework:** Spring Boot 3.x
* **Mimari Yaklaşım:** RESTful API tabanlı, Katmanlı Mimari (Controller, Service, Repository, DTO).
* **Veritabanı (RDBMS):** PostgreSQL 15, Spring Data JPA / Hibernate, Flyway Migration.
* **Mesajlaşma & Loglama:** Apache Kafka (Asenkron log iletimi), Log4j2 + OpenTelemetry (Tracing).
* **Search & Analytics:** OpenSearch & OpenSearch Dashboards (Kibana muadili, Merkezi log izleme).
* **SLA ve İş Akışı (Workflow):** Red Hat jBPM KIE Server (Süreç motoru).
* **Güvenlik (IAM):** Keycloak OAuth2 Resource Server Modülü, JWT Tabanlı Stateless Session yönetimi, `@PreAuthorize` rol tabanlı yetki kontrolü.

### 2.2 Frontend Yığını (Web & Mobile)
* **Web İstemcisi:** ReactJS, Vite (Build aracı), React Router DOM (Yönlendirme), Axios (HTTP Client).
* **Web UI / Stil:** Tailwind CSS v3, Recharts (Grafik/Raporlama), Lucide React (İkonlar).
* **Mobil İstemci:** React Native, Expo CLI, `expo-auth-session` (Mobil OAuth AppAuth uyumluluğu).
* **Frontend Güvenliği:** `@react-keycloak/web` ile entegre Keycloak istemcisi ("ticket-frontend" client).

---

## 3. Sistem Mimarisi Şeması (Component Diagram)

Sistemin bütünleşik yapısını gösteren genel mimari bağlantı şeması aşağıdaki gibidir:

```mermaid
graph TD
    %% İstemci Katmanı
    subgraph Clients ["İstemciler (Clients)"]
        ReactUI["React Web App \n (Customer & Agent Portal)"]
        ReactNative["React Native Mobile"]
    end

    %% API Gateway & Identity Manager
    subgraph Identity ["Kimlik ve Erişim Katmanı"]
        Keycloak["Keycloak IAM Server (Port: 8180) \n (SSO, OAuth2, JWT)"]
    end

    %% Backend Servisleri
    subgraph Backend ["Backend Katmanı (Spring Boot)"]
        TicketAPI["Ticket Controller"]
        CommentAPI["Comment/Worklog Controller"]
        ReportAPI["Reporting Controller"]
        FileAPI["Attachment (File) Controller"]
        
        TicketService["Ticket Service \n (Business Logic)"]
        JbpmService["jBPM Service (Integration)"]
    end

    %% Veri ve Süreç Katmanı
    subgraph DB_Layer ["Veri ve Süreç Katmanı"]
        PostgreSQL[("PostgreSQL DB \n (Ticket, User, Worklog)")]
        jBPM["jBPM KIE Server \n (Workflow & SLA)"]
    end

    %% Gözlemlenebilirlik (Observability) Katmanı
    subgraph Observability ["Loglama & Gözlemlenebilirlik (ELK alternatifi)"]
        Kafka{"Apache Kafka \n (Message Broker)"}
        Zookeeper("Zookeeper")
        OpenSearch[("OpenSearch Node")]
        Dashboard["OpenSearch Dashboard \n (Port: 5601)"]
    end

    %% Bağlantılar
    ReactUI -.->|"1. Authenticate"| Keycloak
    ReactNative -.->|"1. Authenticate"| Keycloak
    
    ReactUI ==>|"2. REST API (Bearer Token)"| Backend
    ReactNative ==>|"2. REST API (Bearer Token)"| Backend
    Backend -.->|"3. Validate Token"| Keycloak
    
    TicketAPI --> TicketService
    CommentAPI --> TicketService
    ReportAPI --> TicketService
    
    TicketService ==>|"4. CRUD"| PostgreSQL
    Keycloak ==>|"Kullanıcı Verileri"| PostgreSQL
    
    TicketService -->|"REST Call"| JbpmService
    JbpmService ==>|"5. Start Process"| jBPM
    
    Backend -.->|"Log4j2 JSON Appender"| Kafka
    Zookeeper --- Kafka
    Kafka -.->|"Logstash/Connector"| OpenSearch
    OpenSearch --- Dashboard

    classDef db fill:#f9f,stroke:#333,stroke-width:2px;
    class PostgreSQL,OpenSearch db;
```

---

## 4. Veritabanı (Database) Tasarımı (ER Diagram / Şema)

Uygulamadaki temel varlıklar birbirleriyle ilişkili bir biçimde tasarlanmıştır. Şema aşağıda belirtilmiştir:

```mermaid
erDiagram
    USERS {
        UUID id PK
        String username "Keycloak User ID/Username"
        String email
        String firstName
        String lastName
        String role "CUSTOMER, AGENT, MANAGER"
        TimeStamp createdAt
    }
    
    TICKETS {
        Long id PK
        String title
        Text description
        String status "NEW, IN_PROGRESS, RESOLVED, CLOSED, WAITING_FOR_CUSTOMER"
        String priority "LOW, MEDIUM, HIGH, CRITICAL"
        String product "Hardware, Software, Network"
        UUID customer_id FK
        UUID assignee_id FK "Zorunlu değil, Agent"
        String jbpmProcessInstanceId "SLA takibi için süreç ID"
        TimeStamp createdAt
        TimeStamp updatedAt
    }

    COMMENTS {
        Long id PK
        Text content
        Boolean isInternal "Müşteri görebilir/göremez bayrağı"
        Long ticket_id FK
        UUID author_id FK
        TimeStamp createdAt
    }

    WORKLOGS {
        Long id PK
        Integer timeSpentMinutes "Harcanan Efor"
        String description
        Long ticket_id FK
        UUID agent_id FK
        TimeStamp recordedAt
    }
    
    ATTACHMENTS {
        Long id PK
        String fileName
        String fileType
        Long fileSize "Bytes (Max 10MB)"
        String s3ObjectKey "Storage Local/S3 URL"
        Long ticket_id FK
        UUID uploader_id FK
        TimeStamp uploadedAt
    }

    USERS ||--o{ TICKETS : "Creates (Customer)"
    USERS ||--o{ TICKETS : "Assigned To (Agent)"
    TICKETS ||--o{ COMMENTS : "has"
    USERS ||--o{ COMMENTS : "writes"
    TICKETS ||--o{ WORKLOGS : "has"
    USERS ||--o{ WORKLOGS : "logs time"
    TICKETS ||--o{ ATTACHMENTS : "has"
    USERS ||--o{ ATTACHMENTS : "uploads"
```

### Tablo / Entity Açıklamaları
1. **User (Kullanıcı Tablosu):** Keycloak ile senkronize ilerleyen, kullanıcıları (Müşteri, Temsilci, Yönetici) ve "Role" bilgilerini tutan çekirdek tablodur. 
2. **Ticket (Talep Tablosu):** Tüm yardım masası işlemlerinin ortak noktası olan yapı. İlişkisel olarak Customer `ManyToOne` iken, Yorumlar (Comments) ve İş Kayıtları (Worklogs) yönünden `OneToMany` ilişkisine sahiptir.
3. **Comment (Yorum):** Yazışmaların tutulduğu tablo. `isInternal` bayrağı boolean bir kolondur; True ise müşteri yorumu okuyamaz, sadece diğer *Agent* ve *Manager*'lar görebilir.
4. **Worklog (Efor Kaydı Tablosu):** Bir SLA (Hizmet Seviyesi) yönetiminin parçası olarak, destek ekiplerinin ticket bazında kaç dakika zaman harcadığını toplayan maliyet tablosudur.
5. **Attachment (Ek Dosya):** Multipart (jpg, png, txt, log vs.) dosyaların Meta-datası (Dosya türü, dosya boyutu, S3 URI formatı) tutulur, dosya limitleri Spring katmanında (Max 10MB) kontrol edilir.

---

## 5. API Endpoint Standartları (REST)

Backend sisteminin dışa açtığı uç noktalarından bazıları standart (JSON) formatında şu şekildedir:

### Ticket Controllers ( `/api/tickets` )
* `GET /api/tickets` : (Role: CUSTOMER, AGENT, MANAGER) Müşteri ise kendi ticketlarını, Agent/Manager ise tüm aktif süreç kuyruğunu döndürür.
* `POST /api/tickets` : (Role: CUSTOMER) Yeni bir Ticket oluşturur; bu esnada arka planda jBPM servisine trigger yollanır (Process Instance üretilir).
* `GET /api/tickets/{id}` : Tekil bilet tüm detayları ile getirilir (Ticket Detay objesi).
* `PUT /api/tickets/{id}/status` : (Role: AGENT) Ticket statü adımlarını değiştirir ("In Progress" vb).
* `PUT /api/tickets/{id}/assign` : (Role: AGENT) Müsait durumdaki bir ajan bileti kendi üzerine ("Assignee") atar.
* `POST /api/tickets/{id}/comments` : Mevcut bir bilete yorum objesi (`{content, isInternal}`) ekler.
* `POST /api/tickets/{id}/worklogs` : Agent çalışma eforlarını süre bazıyla ekler (`{timeSpentMinutes, description}`).
* `POST /api/tickets/{id}/attachments` : `multipart/form-data` kullanılarak Max 10MB sınırla dosya upload işlemidir.

### Report Controllers ( `/api/reports` )
* `GET /api/reports/tickets-by-status` : (Role: MANAGER) Agent Workspace'in üst tarafında bulunan Recharts Grafiğine "Duruma Göre Ticket" (NEW: 5, RESOLVED: 3) sayılarını Aggregate(Count) edip JSON Map döner.

---

## 6. Proje Çıktıları ve Kullanıcı Arayüzü Ekran Görüntüleri

Bu bölümde tasarlanan mimarinin hayata geçirilmiş son kullanıcı React ve React Native arayüzlerine ait örnekler paylaşılmıştır.

### 6.1 Gelişmiş Kimlik Doğrulama (Keycloak IAM) Ekranı
**Açıklama:** Standart güvenlik protokolü OAuth2 kullanılarak "Ticket-Realm" üzerinden sunulan Merkezi Login sayfası. Role Based Security kurallarına uygun token (JWT) sağlanır.
*(Lütfen buraya 'TICKET-REALM Sign in' veya Keycloak admin giriş resmini kopyalayıp yapıştırın.)*

### 6.2 Genel Karşılama Sayfası (Landing Page)
**Açıklama:** Sistemin giriş ekranı. Modern UI Design (Tailwind Gradient ve Lucide icon'lar) prensiplerine sadık kalarak, müşteri veya ajana doğru portallara erişim sunar. Animasyonlu öğelerle kullanıcı etkileşimi yüksek tutulmuştur.
*(Lütfen buraya "Modern IT Service Management" yazan ana sayfanın resmini kopyalayıp yapıştırın.)*

### 6.3 Müşteri Portalı ve Ticket Oluşturma (Create Modal) Formu
**Açıklama:** Standart son kullanıcının (`customer`) gördüğü, kendi taleplerinin statülerini ve önceliklerini listelediği ekran. Sağ tarafta "Create New Ticket" Modal (pop-up) bileşeni mevcuttur. React Context State kullanılarak dinamik yönetilir.
*(Lütfen buraya "Create New Ticket" formunu içeren 'Müşteri paneli' ekran görüntüsünü kopyalayıp yapıştırın.)*

### 6.4 Temsilci "Agent" Alanı ve Yönetici Grafikleri (Dashboards)
**Açıklama:** Destek ajanının (`agent`) ve yöneticinin (`manager`) çalıştığı havuzdur. Filter ve Search opsiyonları ile liste görünümü (Queue) mevcuttur. Manager yetkisinde Recharts (BarChart) kullanılarak sistemin anlık istatistikleri görselleştirilmektedir. Ataması yapılmamış ("Unassigned") talepler Agent tarafından `Assign To Me` metodu ile devralınır.
*(Lütfen buraya, giriş yaptıktan sonra "Manager Dashboard" grafiklerinin göründüğü ve altındaki tabloların olduğu Agent panelinin resmini  kopyalayıp yapıştırın.)*

---
**Öğrenci Adı Soyadı/Numarası:** [Adınızı Yazınız]
**Hazırlanan Proje Grubu:** Toyota Projeleri Genel Teknik Gereksinimleri Kapasitesi
