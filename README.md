###  Bug Report: Document Control - New Revision

####  ขั้นตอนการเกิดบัค (Steps to Reproduce)
1. เข้าไปที่เมนู **Document Control** → **Create Document**
2. เลือกแท็บ **New Revision**
3. ที่ช่อง **"Document to revise"** เลือกไฟล์ `BAY-FM-MGT-001-R.01` หรือ `BAY-FM-PIS-003`
4. สังเกตที่ไอคอนดาวน์โหลดของเบราว์เซอร์ และช่องพรีวิว (Preview) ด้านล่าง
5. กดปุ่มลูกศรไปหน้าถัดไป (Next) หลาย ๆ ครั้ง

####  ผลลัพธ์ที่เกิดขึ้นจริง (Actual Result)
* *(ไฟล์ดาวน์โหลดซ้ำหลายรอบ, ไม่แสดงหน้าพรีวิวเอกสาร)*

####  ผลลัพธ์ที่คาดหวัง (Expected Result)
* *(ควรมีหน้าพรีวิวเอกสาร,ไม่มีการดาวโหลดไฟล์เมื่อกดที่เอกสาร)*

#### สภาพแวดล้อม (Environment)
* **Browser:** *(Chrome, Edge)*
* **OS:** *(Windows 11 Pro)*
