# รายงานแบบฝึกหัด Socket API & Docker (Assignment 1 & 2)

**ข้อมูลผู้จัดทำ**
* ชื่อ-นามสกุล: ธำรงชัย ฉาไธสง
* รหัสนักศึกษา: 6714951013
* กลุ่ม/เซคชัน: 1
---

## 🛠️ แบบฝึกหัดที่ 1: ระบบ Chat ด้วย Docker (2 Clients & 1 Server)

### คำอธิบายการทำงาน
ระบบแชทนี้ประยุกต์ใช้ Socket API แบบ TCP ในการส่งข้อมูลระหว่าง Client 2 ตัว ผ่าน Server กลาง โดยรันอยู่ในรูปแบบของ Docker Multi-container และใช้ Docker Compose ในการจัดการ

### ขั้นตอนการเริ่มทำงาน (How to run)
1. เปิด Terminal และเข้าไปที่โฟลเดอร์แบบฝึกหัดที่ 1:
   ```bash
   cd exercise-1
   ```
2. สั่งรันคอนเทนเนอร์ทั้งหมดผ่าน Docker Compose:
   ```bash
   docker-compose up --build
   ```
3. การเข้าใช้งาน Client:
   * เปิด Terminal ใหม่เพื่อเข้าคอนเทนเนอร์ Client 1:
     ```bash
     docker exec -it chat_client1 python client.py
     ```
   * เปิด Terminal ใหม่เพื่อเข้าคอนเทนเนอร์ Client 2:
     ```bash
     docker exec -it chat_client2 python client.py
     ```
<img width="952" height="1079" alt="Screenshot 2026-11-27 132322" src="https://github.com/user-attachments/assets/2537d299-9949-49d8-a308-454df87777f7" />
<img width="953" height="1079" alt="Screenshot 2026-11-27 132304" src="https://github.com/user-attachments/assets/cddec122-227d-497b-bf7e-027bfb5c64fe" />
<img width="1919" height="1079" alt="Screenshot 2026-11-27 132118" src="https://github.com/user-attachments/assets/20fb5dc6-4934-471a-91b4-bfa4ad522159" />





---

## 🌐 แบบฝึกหัดที่ 2: เว็บแอปพลิเคชัน Flask และ Socket Server

### คำอธิบายการทำงาน
แอปพลิเคชันหน้าเว็บพัฒนาด้วย Flask รับข้อความผ่านการกดส่งฟอร์ม (POST Method) จากนั้น Flask จะทำหน้าที่เป็น Client ส่งข้อความนั้นต่อไปยัง Socket Server เพื่อทำการสะท้อนข้อมูลกลับ (Echo) และแสดงผลบนหน้าเว็บ

### ขั้นตอนการเริ่มทำงาน (How to run)
1. เปิด Terminal และเข้าไปที่โฟลเดอร์แบบฝึกหัดที่ 2:
   ```bash
   cd exercise-2
   ```
2. สั่งรัน Docker Compose:
   ```bash
   docker-compose up --build
   ```
3. เปิดเว็บเบราว์เซอร์ไปที่ลิงก์: `http://localhost:5000` เพื่อทำการทดสอบส่งข้อความ

---

## 🧹 วิธีการหยุดการทำงานและเคลียร์ Resources (สำหรับทั้งสองแบบฝึกหัด)
ใช้คำสั่งนี้ในโฟลเดอร์ที่มีไฟล์ `docker-compose.yml`:
```bash
docker-compose down
```
<img width="1919" height="1079" alt="Screenshot 2026-11-27 132901" src="https://github.com/user-attachments/assets/66f3cd34-44c7-4c59-891f-85597bd81425" />

<img width="956" height="1079" alt="Screenshot 2026-11-27 132835" src="https://github.com/user-attachments/assets/84d1d583-888f-4ad3-ae45-3d9f5583854e" />
