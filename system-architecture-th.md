# เอกสารโครงสร้างระบบและการเชื่อมต่อระบบ

## 1. วัตถุประสงค์เอกสาร
เอกสารฉบับนี้จัดทำขึ้นเพื่ออธิบายภาพรวมโครงสร้างระบบของโครงการ `STEM-B` ซึ่งเป็นระบบกลางสำหรับรับคำสั่งงานจากผู้ใช้งาน, ตรวจสอบข้อมูล `Part No / Location`, และเชื่อมต่อไปยังระบบภายนอกเพื่อสั่งงานหุ่นยนต์ AMR ให้เข้ารับ-ส่งงานจริงในพื้นที่ปฏิบัติงาน โดยเอกสารนี้ครอบคลุมหัวข้อดังต่อไปนี้

- โครงสร้างระบบและองค์ประกอบหลัก
- การเชื่อมต่อระหว่างระบบ (Integration)
- การไหลของข้อมูล (Data Flow)
- ลำดับการทำงานของระบบ (Work Flow)
- รายละเอียดทรัพยากรด้านฮาร์ดแวร์และซอฟต์แวร์
- แผนภาพเครือข่ายและแนวทางด้านความมั่นคงปลอดภัย
- แนวทางสำรองข้อมูลและกู้คืนระบบ
- ข้อเสนอเพื่อรองรับการขยายระบบในอนาคต

หมายเหตุ:
เอกสารฉบับนี้อ้างอิงจากข้อมูลที่ผู้ใช้งานให้ไว้ และบริบทที่ตรวจพบจากซอร์สโค้ดปัจจุบันในระบบ `Node.js` ของโครงการ โดยในส่วนที่ยังไม่มีข้อมูลเชิงปฏิบัติการครบถ้วน จะระบุเป็น `ข้อสมมติ` หรือ `ข้อมูลที่ต้องยืนยันเพิ่มเติม`

---

## 2. ขอบเขตระบบ

### 2.1 ขอบเขตการใช้งานหลักในปัจจุบัน
ระบบใช้งานหลักอยู่ที่หน้า `/assign-task` เพื่อให้พนักงานหน้างานสแกน `QR Code / Barcode` สำหรับเรียกหุ่นยนต์ AMR มารับ-ส่งงานจากจุดต้นทางไปยังจุดปลายทาง โดยลักษณะงานหลักคือ

- รับข้อมูลจากการสแกนสินค้า
- ค้นหา `Part No`
- ตรวจสอบตำแหน่งต้นทาง/ปลายทางจากข้อมูล Location
- สร้างคำสั่งงานและส่งต่อไปยังระบบควบคุมหุ่นยนต์
- ติดตามผลการทำงานและบันทึกข้อมูลสำหรับตรวจสอบย้อนหลัง

### 2.2 ระบบที่เกี่ยวข้อง
- ระบบกลาง `STEM-B` พัฒนาด้วย `Node.js`
- ระบบ `RDS` สำหรับ Fleet Management ของ AMR
- ระบบ `WCS` สำหรับเชื่อมต่อข้อมูลจุดจัดเก็บ/จุดปฏิบัติงาน/อุปกรณ์ IoT
- ระบบ `WMS` ในอนาคต สำหรับเชื่อมโยงข้อมูลคลังสินค้าและคำสั่งงานระดับธุรกิจ

### 2.3 ข้อสมมติที่ใช้ในเอกสารฉบับร่างนี้
- `STEM-B` ทำหน้าที่เป็น Application Layer และ Integration Layer ระหว่างผู้ใช้งานกับระบบ AMR
- ข้อมูลตำแหน่ง, กลุ่มจุด, หน้าแสดงผล, และ Master Part No ถูกจัดเก็บในฐานข้อมูลภายในของระบบ
- การสร้างคำสั่งงานจริงไปยังหุ่นยนต์จะดำเนินการผ่าน `RDS` และ/หรือ `WCS` ตามรูปแบบที่หน้างานใช้งานจริง
- ระบบ `WMS` ยังไม่อยู่ในขอบเขตการส่งมอบรอบปัจจุบัน แต่ต้องออกแบบโครงสร้างไว้รองรับการเชื่อมต่อในอนาคต

---

## 3. ภาพรวมสถาปัตยกรรมระบบ

### 3.1 องค์ประกอบหลักของระบบ
- `User Interface` สำหรับพนักงานและผู้ดูแลระบบ
- `Node.js Application Server` สำหรับประมวลผลคำสั่งและให้บริการ API
- `SQLite` สำหรับข้อมูลอ้างอิงภายใน เช่น `Master Part No`, `Locations`, `Pages`, `Members`
- `MySQL` สำหรับเชื่อมข้อมูล `WCS`
- `RDS Integration` สำหรับสั่งงาน Fleet/Robot Mission
- `WCS Integration` สำหรับข้อมูลจุดจัดเก็บ/พื้นที่/อุปกรณ์ IoT
- `Logging` สำหรับจัดเก็บประวัติการทำงานและเหตุการณ์ผิดปกติ

### 3.2 แผนภาพโครงสร้างระบบ
```mermaid
flowchart LR
    U["ผู้ใช้งานหน้างาน<br/>PDA / Mobile / PC"] --> WEB["Web UI<br/>/assign-task"]
    ADMIN["ผู้ดูแลระบบ"] --> CFG["หน้าจัดการข้อมูล<br/>Members / Master Part No / Locations"]

    WEB --> APP["STEM-B Node.js Application"]
    CFG --> APP

    APP --> SQLITE["SQLite<br/>Master Data / User / Location"]
    APP --> MYSQL["MySQL (WCS DB)<br/>Workarea / Area / Stock / IoT Context"]
    APP --> LOG["Application Logs"]
    APP --> TLS["HTTPS / Certificate Layer"]

    APP --> RDS["RDS Fleet Management AMR"]
    MYSQL --> WCS["WCS / IoT Device Layer"]

    WCS --> IOT["IoT Devices / Sensors / Stations"]
    RDS --> AMR["AMR / Robot"]

    WMS["WMS (Future)"] -. planned integration .-> APP
```

### 3.3 คำอธิบายสถาปัตยกรรม
- ผู้ใช้งานเข้าระบบผ่าน Web UI เพื่อสแกนสินค้าและเรียกงาน
- ระบบ `STEM-B` เป็นศูนย์กลางในการรับคำสั่ง, ตรวจสอบข้อมูลอ้างอิง, และประสานการเชื่อมต่อกับระบบภายนอก
- ข้อมูลภายในที่เปลี่ยนไม่บ่อย เช่น `Part No`, `Locations`, `Pages`, `Users` ถูกเก็บใน `SQLite`
- ข้อมูลพื้นที่ปฏิบัติงานหรือจุดจัดเก็บจาก `WCS` ถูกดึงจาก `MySQL`
- ระบบสามารถเปิดใช้งาน `HTTPS` เพื่อรองรับการสแกนกล้องบน Mobile/WebView
- การสั่งงาน AMR จะเชื่อมต่อไปยัง `RDS` ซึ่งเป็นระบบ Fleet Management
- ในอนาคตสามารถเพิ่ม `WMS Integration` เพื่อให้คำสั่งงานมาจากระบบคลังสินค้าโดยตรง

---

## 4. แผนภาพและรายละเอียดโครงสร้างระบบ

### 4.1 โครงสร้างเชิงตรรกะ (Logical Architecture)
```mermaid
flowchart TB
    subgraph Presentation
        P1["Assign Task UI"]
        P2["Login UI"]
        P3["Master Part No UI"]
        P4["Locations UI"]
        P5["Member Management UI"]
    end

    subgraph Application
        A1["Authentication / Access Control"]
        A2["Task Assignment Service"]
        A3["Location & Part Validation"]
        A4["Integration Service"]
        A5["Logging & Monitoring"]
    end

    subgraph Data
        D1["SQLite"]
        D2["MySQL (WCS)"]
        D3["Log Files"]
    end

    subgraph External
        E1["RDS"]
        E2["WCS"]
        E3["WMS (Future)"]
        E4["AMR"]
        E5["IoT Devices"]
    end

    P1 --> A2
    P2 --> A1
    P3 --> A3
    P4 --> A3
    P5 --> A1

    A1 --> D1
    A2 --> A3
    A2 --> A4
    A3 --> D1
    A3 --> D2
    A4 --> E1
    A4 --> E2
    A5 --> D3

    E1 --> E4
    E2 --> E5
    E3 -. future .-> A4
```

### 4.2 โครงสร้างข้อมูลหลัก
ข้อมูลหลักที่ระบบต้องดูแลมีดังนี้

- `Members`
  ใช้สำหรับจัดการผู้ใช้งาน, สิทธิ์, บาร์โค้ด, และข้อมูลเข้าสู่ระบบ
- `Master Part No`
  ใช้เป็นข้อมูลอ้างอิงสำหรับตรวจสอบสินค้า/ชนิดงาน
- `Locations`
  ใช้เก็บข้อมูลตำแหน่งต้นทาง, ปลายทาง, จุดคืน, กลุ่มจุด, และลำดับความสำคัญ
- `WCS Area / Stock / Point`
  ใช้ดึงข้อมูลพื้นที่จัดเก็บหรือจุดปฏิบัติงานจากฐานข้อมูล `WCS`
- `Task / Order`
  ใช้แทนคำสั่งงานที่จะส่งไปยัง `RDS` เพื่อให้หุ่นยนต์ปฏิบัติงาน
- `Logs`
  ใช้บันทึกการทำงานและเหตุการณ์ผิดปกติย้อนหลัง

### 4.3 บทบาทของแต่ละส่วน
- `Assign Task`
  ส่วนใช้งานหลักสำหรับสร้างงานจากการสแกน
- `Location Management`
  ส่วนกำหนด mapping ระหว่าง `Part No`, ตำแหน่ง, และจุดปฏิบัติงาน
- `Master Part No`
  ส่วนกำหนดสินค้า/ชนิดงานที่อนุญาตให้ระบบรู้จัก
- `Integration Layer`
  เป็นชั้นกลางสำหรับเชื่อม `RDS`, `WCS`, และอนาคต `WMS`
- `Security Layer`
  รองรับการเข้ารหัสผ่าน `HTTPS`, การจำกัดสิทธิ์ผู้ใช้งาน, และการควบคุมการเข้าถึงระบบ

---

## 5. การเชื่อมต่อระหว่างระบบ (Integration)

### 5.1 แผนภาพ Integration
```mermaid
flowchart LR
    UI["ผู้ใช้งาน / Scanner"] --> APP["STEM-B Node.js"]
    APP --> SQLI["SQLite"]
    APP --> WCSDB["MySQL : WCS Database"]
    APP --> RDSAPI["RDS API"]
    WCSDB --> WCS["WCS"]
    WCS --> IOT["IoT Device / Station / Stock Point"]
    RDSAPI --> ROBOT["AMR Fleet / Robot"]
    WMS["WMS (Future)"] -. API / Event / Batch .-> APP
```

### 5.2 รายละเอียด Integration แต่ละระบบ

#### 5.2.1 STEM-B กับ RDS
วัตถุประสงค์:
- ส่งคำสั่งงานให้ Fleet Management จัดสรรและสั่งหุ่นยนต์
- รับสถานะคำสั่งงานหรือผลการทำงานกลับมาใช้แสดงผลและติดตามงาน

รูปแบบข้อมูลที่คาดว่าจะเชื่อม:
- `Order / Task ID`
- `Part No`
- `Start Location`
- `Destination Location`
- `Robot ID` หรือ `Assign AGV`
- `Priority`
- `Task Status`

แนวทางเชื่อมต่อ:
- ใช้ `REST API` แบบ `JSON`
- แยกชั้น Integration ออกจาก Business Logic
- รองรับ timeout, retry, และ error handling

#### 5.2.2 STEM-B กับ WCS
วัตถุประสงค์:
- ใช้ข้อมูล `Workarea`, `Area`, `Point`, `Stock`, หรือสถานะจุดปฏิบัติงาน
- ใช้เป็นตัวกลางเชื่อมกับอุปกรณ์ `IoT`

ข้อมูลที่ใช้งาน:
- พื้นที่ปฏิบัติงาน
- จุดจัดเก็บ
- จุดวาง/รับสินค้า
- สถานะใช้งานของจุด
- ข้อมูลอุปกรณ์หรือสถานีหน้างาน

#### 5.2.3 STEM-B กับ WMS ในอนาคต
วัตถุประสงค์:
- รับคำสั่งงานคลังสินค้าแบบอัตโนมัติ
- อ้างอิงข้อมูลสินค้า, lot, และสถานะการจัดเก็บจากระบบคลัง

แนวทางออกแบบรองรับไว้ล่วงหน้า:
- เพิ่ม Integration Adapter สำหรับ `WMS`
- แยก `Task Source` เป็น `Manual / WMS / IoT Trigger`
- กำหนด Canonical Data Model กลาง เช่น `Job Request`, `Material Move Order`

---

## 6. การไหลของข้อมูล (Data Flow)

### 6.1 แผนภาพ Data Flow ระดับภาพรวม
```mermaid
flowchart TD
    S1["สแกน QR/Barcode"] --> S2["STEM-B รับข้อมูลสแกน"]
    S2 --> S3["ตรวจสอบ Part No"]
    S3 --> S4["ค้นหา Location / Mapping"]
    S4 --> S5["ตรวจสอบข้อมูลประกอบจาก WCS"]
    S5 --> S6["สร้างคำสั่งงาน"]
    S6 --> S7["ส่ง API ไปยัง RDS"]
    S7 --> S8["RDS สั่งงานหุ่นยนต์"]
    S8 --> S9["หุ่นยนต์ปฏิบัติงาน"]
    S9 --> S10["ส่งสถานะกลับ"]
    S10 --> S11["บันทึก Log / แสดงผลให้ผู้ใช้"]
```

### 6.2 รายละเอียด Data Flow

#### ขั้นตอนที่ 1 รับข้อมูลการสแกน
- ผู้ใช้งานสแกน `QR Code / Barcode`
- ระบบรับค่ารหัสสินค้า, `Part No`, หรือรหัสที่ใช้ค้นหางาน

#### ขั้นตอนที่ 2 ตรวจสอบข้อมูลสินค้า
- ระบบนำค่าที่สแกนไปตรวจสอบกับ `Master Part No`
- หากไม่พบข้อมูล ระบบต้องแจ้งเตือนผู้ใช้งานทันที

#### ขั้นตอนที่ 3 ค้นหาตำแหน่ง
- ระบบค้นหาตำแหน่งต้นทาง/ปลายทางจาก `Location Mapping`
- ระบบอาจตรวจสอบเงื่อนไขเพิ่มเติม เช่น ประเภทงาน `FG / Empty`, กลุ่มจุด, priority

#### ขั้นตอนที่ 4 ตรวจสอบข้อมูลจาก WCS
- ระบบเรียกดูข้อมูลพื้นที่หรือ stock point จาก `WCS`
- ใช้ยืนยันว่าจุดดังกล่าวยังพร้อมใช้งานหรือสอดคล้องกับโครงสร้างจริง

#### ขั้นตอนที่ 5 สร้างคำสั่งงาน
- ระบบสร้าง `Task Payload` สำหรับส่งต่อไปยัง `RDS`
- ระบุข้อมูลสำคัญ เช่น จุดเริ่มต้น, จุดปลายทาง, ชนิดงาน, ความสำคัญ, หุ่นที่กำหนดถ้ามี

#### ขั้นตอนที่ 6 สั่งงานหุ่นยนต์ผ่าน RDS
- ระบบส่ง API ไปยัง `RDS`
- เมื่อ `RDS` ตอบรับ ระบบบันทึก `Order ID / Task ID`

#### ขั้นตอนที่ 7 ติดตามสถานะ
- ระบบติดตามผลการทำงานจาก `RDS` หรือผ่าน callback/polling
- แสดงสถานะ เช่น `Pending`, `Assigned`, `Running`, `Completed`, `Failed`

#### ขั้นตอนที่ 8 บันทึกประวัติ
- บันทึก log การสแกน, การสร้างงาน, การตอบกลับจาก `RDS`, และเหตุการณ์ผิดพลาด
- เก็บข้อมูลสำหรับ audit และวิเคราะห์ปัญหา

---

## 7. ลำดับการทำงานของระบบ (Work Flow)

### 7.1 Workflow งานหลัก `/assign-task`
```mermaid
sequenceDiagram
    participant U as User
    participant UI as Assign Task UI
    participant APP as STEM-B
    participant DB as SQLite/MySQL
    participant RDS as RDS
    participant AMR as Robot

    U->>UI: สแกน QR/Barcode
    UI->>APP: ส่งข้อมูลสแกน
    APP->>DB: ตรวจสอบ Part No และ Location
    DB-->>APP: ส่งข้อมูล Mapping
    APP->>APP: สร้างคำสั่งงาน
    APP->>RDS: ส่ง Order / Task API
    RDS-->>APP: ตอบกลับ Order ID / Status
    APP-->>UI: แจ้งผลการสร้างงาน
    RDS->>AMR: Dispatch งาน
    AMR-->>RDS: สถานะการทำงาน
    RDS-->>APP: สถานะงาน
    APP-->>UI: แสดงผลสถานะล่าสุด
```

### 7.2 Workflow สำหรับผู้ดูแลระบบ
- เพิ่ม/แก้ไข `Master Part No`
- เพิ่ม/แก้ไข `Location`
- กำหนด mapping ตำแหน่งให้สอดคล้องกับจุดใช้งานจริง
- จัดการผู้ใช้งานและสิทธิ์เข้าถึงระบบ
- ตรวจสอบ log และสถานะการเชื่อมต่อระบบ

### 7.3 Workflow กรณีผิดพลาด
- ถ้าสแกนไม่ถูกต้อง ให้แจ้งเตือนและไม่สร้างงาน
- ถ้าไม่พบ `Part No` ให้หยุดกระบวนการและแจ้งผู้ดูแล
- ถ้าไม่พบ `Location Mapping` ให้หยุดกระบวนการและแจ้งผู้ดูแล
- ถ้า `RDS` ไม่ตอบสนอง ให้บันทึก log, แจ้งเตือน, และอนุญาตให้ retry
- ถ้า `WCS` ไม่พร้อมใช้งาน ให้ใช้ข้อมูล cache เฉพาะกรณีที่กำหนดไว้เท่านั้น

---

## 8. รายละเอียดทรัพยากรด้านฮาร์ดแวร์และซอฟต์แวร์

### 8.1 ฮาร์ดแวร์ที่เกี่ยวข้อง

#### 8.1.1 Application Server
ขั้นต่ำแนะนำ:
- CPU 4 Cores
- RAM 8 GB
- SSD 256 GB
- Network 1 Gbps

แนะนำสำหรับ Production:
- CPU 8 Cores
- RAM 16 GB
- SSD 512 GB ขึ้นไป
- Dual LAN หรือแยก VLAN ตามนโยบายโรงงาน
- UPS สำหรับป้องกันไฟตก/ไฟดับ

#### 8.1.2 Client Devices
- PDA Scanner หรือ Handheld Scanner
- Tablet / Mobile สำหรับสแกนผ่านกล้อง
- PC สำหรับผู้ดูแลระบบ

#### 8.1.3 ระบบภายนอก
- Server ของ `RDS`
- Server ของ `WCS`
- เครือข่ายสำหรับ AMR / IoT / Access Point ในพื้นที่หน้างาน

### 8.2 ซอฟต์แวร์ที่เกี่ยวข้อง

#### 8.2.1 Software Stack หลัก
- `Node.js` สำหรับ Application Server
- `Express` สำหรับ Web/API Layer
- `SQLite` สำหรับข้อมูลภายในระบบ
- `MySQL / MariaDB` สำหรับข้อมูล `WCS`
- `Axios` สำหรับเรียก API ภายนอก
- `HTML / JavaScript / Bootstrap / AdminLTE` สำหรับหน้าจอผู้ใช้งาน

#### 8.2.2 Software ฝั่งระบบปฏิบัติการ
- Windows Server หรือ Linux Server ตามมาตรฐานผู้ว่าจ้าง
- Reverse Proxy เพิ่มเติมได้ เช่น `Nginx` หรือ `IIS` หากต้องการแบ่งชั้นระบบ
- ระบบสำรองข้อมูลและ Anti-virus/Endpoint Protection

### 8.3 ตารางทรัพยากร
| รายการ | รายละเอียด |
|---|---|
| Application Runtime | Node.js |
| Web Framework | Express |
| Internal DB | SQLite |
| External DB | MySQL (WCS) |
| Integration | REST API / JSON |
| Security Transport | HTTP/HTTPS |
| Log Storage | File-based Logs |
| Client | Browser, PDA, Mobile |

---

## 9. แผนภาพการเชื่อมต่อเครือข่ายและการรักษาความปลอดภัย

### 9.1 แผนภาพเครือข่าย
```mermaid
flowchart LR
    subgraph UserZone["User / Operation Zone"]
        U1["PDA / Mobile / PC"]
    end

    subgraph AppZone["Application Zone"]
        APP["STEM-B Application Server"]
        DB1["SQLite Local Storage"]
        LOG["Log Storage"]
    end

    subgraph ControlZone["Control / Automation Zone"]
        WCS["WCS Server / DB"]
        RDS["RDS Server"]
        IOT["IoT Devices / Station"]
        AMR["AMR Fleet"]
    end

    subgraph FutureZone["Future Integration Zone"]
        WMS["WMS"]
    end

    U1 -->|HTTPS| APP
    APP --> DB1
    APP --> LOG
    APP -->|DB/API| WCS
    APP -->|API| RDS
    WCS --> IOT
    RDS --> AMR
    WMS -. future API .-> APP
```

### 9.2 แนวทางความมั่นคงปลอดภัย

#### 9.2.1 ด้านเครือข่าย
- แยก Segment เครือข่ายระหว่าง `User Zone`, `Application Zone`, และ `Control Zone`
- อนุญาตเฉพาะพอร์ตที่จำเป็นระหว่างระบบ
- จำกัด IP ที่สามารถเรียก `RDS/WCS API` ได้
- ใช้ Firewall และ ACL ควบคุมการเข้าถึง

#### 9.2.2 ด้านการสื่อสาร
- ใช้ `HTTPS/TLS` สำหรับการเข้าใช้งาน Web UI
- ใช้ certificate ที่ออกโดย CA ภายในองค์กรหรือ CA ที่เชื่อถือได้
- หาก `RDS/WCS` รองรับ ควรเข้ารหัสฝั่ง API ทั้งหมด

#### 9.2.3 ด้านผู้ใช้งานและสิทธิ์
- แยกบทบาทผู้ใช้งาน เช่น `Admin`, `Operator`, `Viewer`
- ใช้รหัสผ่านที่เข้มงวด
- ควรเปลี่ยนจากเก็บรหัสผ่านแบบ plain text เป็น `Password Hash`
- ควรเพิ่ม session/token ฝั่ง server สำหรับ production
- บันทึกประวัติการ login และการแก้ไขข้อมูลสำคัญ

#### 9.2.4 ด้านระบบและข้อมูล
- แยกไฟล์ config ที่มี credential ออกจาก source code
- ใช้ environment variables หรือ secret manager
- เปิด log สำหรับ error, integration failure, และ admin action
- กำหนด retention log อย่างน้อย 90-180 วันตามนโยบายผู้ว่าจ้าง

### 9.3 ข้อเสนอเชิงปรับปรุงด้านความปลอดภัย
- เพิ่ม Reverse Proxy + Web Application Firewall ถ้าระบบเปิดใช้งานกว้าง
- เข้ารหัสข้อมูลสำคัญในไฟล์ backup
- จัดทำ Hardening Checklist สำหรับ Server ก่อนขึ้น Production
- กำหนด Disaster Recovery Runbook สำหรับกรณีระบบล่มหรือ DB เสียหาย

---

## 10. แนวทางการสำรองข้อมูลและกู้คืนระบบ

### 10.1 ข้อมูลที่ต้องสำรอง
- ฐานข้อมูล `SQLite`
- ฐานข้อมูล `MySQL` เฉพาะ schema/ตารางที่ระบบใช้งาน
- ไฟล์ `config`
- ไฟล์ certificate / key
- ไฟล์ log ที่ต้องใช้ตรวจสอบย้อนหลัง
- ไฟล์ upload หรือไฟล์ประกอบระบบ

### 10.2 แผนการสำรองข้อมูล

#### 10.2.1 ระดับแนะนำ
- สำรอง `SQLite` รายวัน
- สำรอง `MySQL` รายวัน
- สำรองไฟล์ config และ certificate ทุกครั้งที่มีการเปลี่ยนแปลง
- เก็บ backup อย่างน้อย 7 ชุดรายวัน, 4 ชุดรายสัปดาห์, 3 ชุดรายเดือน

#### 10.2.2 รูปแบบสำรอง
- `Full Backup` รายวันนอกเวลาปฏิบัติงาน
- `Incremental Backup` ถ้าผู้ว่าจ้างมีระบบกลางรองรับ
- จัดเก็บทั้งแบบ `On-site` และ `Off-site`

### 10.3 ขั้นตอนกู้คืนระบบ

#### กรณี Application Server เสียหาย
1. ติดตั้ง Server ใหม่ตามมาตรฐาน
2. ติดตั้ง Runtime และ Dependencies
3. กู้คืน source/application package
4. กู้คืนไฟล์ config และ certificate
5. กู้คืน `SQLite` และเชื่อม `MySQL/WCS`
6. ทดสอบ login, assign task, และ integration

#### กรณีฐานข้อมูล SQLite เสียหาย
1. หยุดบริการ Application
2. นำไฟล์ backup ล่าสุดกลับมาแทน
3. ตรวจสอบความสมบูรณ์ของตารางสำคัญ
4. เปิดระบบและทดสอบการทำงาน

#### กรณีเชื่อมต่อ RDS/WCS ไม่ได้
1. ตรวจสอบ network path และ firewall
2. ตรวจสอบ credential/API endpoint
3. ทดสอบ health check
4. เปิดแผนปฏิบัติงานชั่วคราวตาม SLA ที่ตกลงไว้

### 10.4 ค่าเป้าหมายที่ควรกำหนดร่วมกับผู้ว่าจ้าง
- `RPO` ไม่เกิน 24 ชั่วโมง
- `RTO` ไม่เกิน 4 ชั่วโมง สำหรับระบบระดับปฏิบัติการ

---

## 11. การรองรับการขยายระบบในอนาคต

### 11.1 ด้านโครงสร้าง
- แยก `Business Logic`, `Integration Layer`, และ `UI Layer`
- เพิ่ม service สำหรับ `Task Orchestration`
- รองรับการแยกฐานข้อมูลระหว่าง `Master Data` กับ `Transaction Data`

### 11.2 ด้าน Integration
- เพิ่ม adapter สำหรับ `WMS`
- รองรับ event-driven integration เช่น webhook, message queue
- ทำ schema กลางสำหรับ `Job Request`

### 11.3 ด้านความพร้อมใช้งาน
- เพิ่ม Monitoring Dashboard
- เพิ่ม Alert เมื่อ `RDS/WCS` ขัดข้อง
- รองรับการ deploy แบบ High Availability หากปริมาณงานเพิ่มขึ้น

### 11.4 ด้านข้อมูล
- เก็บประวัติ task แบบ transaction table แยกจาก master data
- สร้างรายงานการใช้งาน, throughput, failure rate, และ robot utilization

---

## 12. ข้อกำหนดเชิงปฏิบัติการที่ควรระบุในเอกสารส่งมอบจริง
- ชื่อระบบและเวอร์ชันที่ใช้งาน
- รายชื่อ server พร้อม IP/Hostname
- รายชื่อ port ที่ใช้งานจริง
- API endpoint ที่เชื่อมกับ `RDS/WCS`
- รายละเอียด credential management
- SLA / เวลาสำรองข้อมูล / เวลา maintenance window
- รายชื่อผู้ดูแลระบบและผู้รับผิดชอบแต่ละระบบ

---

## 13. ข้อมูลที่ตรวจพบจากซอร์สโค้ดปัจจุบัน
จากการตรวจสอบระบบปัจจุบัน พบองค์ประกอบที่สอดคล้องกับเอกสารนี้ดังนี้

- ระบบใช้ `Node.js` และ `Express`
- มีหน้าใช้งาน `assign-task`, `login`, `locations`, `master-part-no`, `members`
- มีการใช้งาน `SQLite` สำหรับข้อมูลภายในระบบ
- มีการเชื่อมต่อ `MySQL` สำหรับข้อมูล `WCS`
- รองรับ `HTTP` และสามารถเปิด `HTTPS` ได้ด้วย certificate
- มีระบบ log แบบ file-based

ข้อสังเกตสำคัญ:
- หน้า `/assign-task` ที่พบในซอร์สปัจจุบันยังมีลักษณะเป็นหน้าจอ UI จำลอง workflow และยังควรยืนยันร่วมกันอีกครั้งว่าการสร้าง `order` ไป `RDS` ใน production ใช้ logic ชุดใด
- แนวทางด้าน `Security` ฝั่ง production ควรเสริมเรื่อง session management, password hashing, และ secret management ก่อนใช้งานจริงเต็มรูปแบบ

---

## 14. ข้อมูลที่ต้องยืนยันเพิ่มเติมก่อนออกเอกสารฉบับ Final
กรุณายืนยันข้อมูลต่อไปนี้ เพื่อให้ผมจัดทำเอกสารฉบับสมบูรณ์สำหรับผู้ว่าจ้างได้ตรงที่สุด

1. `RDS` เชื่อมแบบไหนแน่
   ใช้ REST API endpoint อะไร, ส่ง field อะไร, และรับสถานะกลับแบบไหน

2. `/assign-task` ของจริงมี flow อย่างไร
   หลังสแกนแล้วใช้ `Part No` ไปหา `Location` จากตารางไหน และต้นทาง/ปลายทางตัดสินใจจากเงื่อนไขอะไร

3. `WCS` มีหน้าที่อะไรใน flow ปัจจุบัน
   ใช้เพียงอ่านข้อมูลจุด/stock หรือใช้เป็นตัวสั่งอุปกรณ์ IoT ด้วย

4. มีฐานข้อมูล Production จริงกี่ตัว
   เช่น `SQLite + MySQL(WCS) + MySQL(RDS)` หรือมากกว่านั้น

5. เครื่องจริงติดตั้งที่ไหน
   On-premise server, IPC, Mini PC, หรือ VM

6. ต้องการระดับความปลอดภัยแบบใด
   ใช้งานเฉพาะวง LAN โรงงาน หรือมี remote access จากภายนอกด้วย

7. ต้องการให้เอกสารเป็นรูปแบบไหน
   เช่น `Word/PDF`, `Markdown`, หรือให้ผมจัดเป็นรูปแบบสารบัญพร้อมหัวข้อสำหรับคัดลอกลงเอกสารราชการ/เอกสารส่งมอบ

---

## 15. ข้อเสนอแนะสำหรับเอกสารฉบับส่งผู้ว่าจ้าง
แนะนำให้แยกเอกสารเป็น 3 ชุด

- `System Architecture Document`
  สำหรับอธิบายโครงสร้างระบบ, integration, network, security, backup

- `System Operation Manual`
  สำหรับขั้นตอนใช้งานจริงของ operator และ admin

- `Interface Control Document`
  สำหรับอธิบายรายละเอียด API ระหว่าง `STEM-B`, `RDS`, `WCS`, และอนาคต `WMS`

หากต้องการ ผมสามารถช่วยต่อให้ได้อีก 2 แบบ

- ทำเป็น `ฉบับสรุปพร้อมส่งลูกค้า` ภาษาไทยทางการ
- ทำเป็น `ฉบับละเอียดเชิงเทคนิค` พร้อมตาราง API, ER/DB, และ sequence diagram เพิ่มเติม
