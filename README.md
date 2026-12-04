### 2. วิธีเขียน README.md และการแนบภาพหน้าจอ

ในไฟล์ `README.md` ควรมีเนื้อหาที่กระชับและแสดงภาพผลลัพธ์การทำงานอย่างชัดเจน ตัวอย่างการเขียนโค้ด Markdown:

```markdown
# ระบบตรวจสอบสถานะเซิร์ฟเวอร์ (Server Status Monitor)

ระบบสำหรับตรวจสอบสถานะการเชื่อมต่อของเซิร์ฟเวอร์แบบ Real-time

## สมาชิกผู้พัฒนา
- นายบัณฑิตวงศ์ ดวงแก้ว  (รหัสนักศึกษา 6814951012)

## วิธีการติดตั้งและรันระบบ
1. Clone repository นี้ไปยังเครื่องคอมพิวเตอร์ของคุณ
2. ตั้งค่าเซิร์ฟเวอร์ที่ต้องการทดสอบใน `config/servers.json`
3. รันคำสั่ง:
   ```bash
   docker-compose up -d
   ```

## ผลการทดสอบการทำงาน
### ภาพแสดงสถานะระบบตอนปกติ (Online)
![Server Online](docs/screenshots/dashboard-online.png)
<img width="1919" height="1079" alt="Screenshot 2026-12-04 105956" src="https://github.com/user-attachments/assets/fa0b1379-9da8-4f0e-b856-91b21005154c" />

### ภาพแสดงสถานะระบบตอนจำลองการล่ม (Offline)
![Server Offline](docs/screenshots/dashboard-offline.png)
<img width="1919" height="1079" alt="Screenshot 2026-12-04 112050" src="https://github.com/user-attachments/assets/2f0b6d53-8b37-48c5-902e-9674be99f498" />
<img width="1919" height="1079" alt="Screenshot 2026-12-04 112323" src="https://github.com/user-attachments/assets/b4583c68-a583-4eb6-a9c5-49409da770ed" />

```
