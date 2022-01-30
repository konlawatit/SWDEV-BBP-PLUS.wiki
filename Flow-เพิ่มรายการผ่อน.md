## User Flow
<img src="https://cdn.discordapp.com/attachments/931911326618488883/934503147890696212/unknown.png" alt="" width="1000" height="150"/>

 1. `เมื่อผู้ใช้งานเข้าสู่หน้า Dashboard ที่เป็นหน้าหลักของแอพพลิเคชั่น ผู้ใช้งาน Click Tab Installment(รายการผ่อน) จาก Navigation Bar ของหน้า Dashboard จะเข้าไปสู่หน้าของ Installment(รายการผ่อน)`
 2. `ผู้ใช้งานเลือกกดปุ่ม เพิ่มรายการผ่อน จากหน้า Installment(รายการผ่อน) เพื่อเปลี่ยนไปยังหน้า Add Installment (กรอกมูลการผ่อน)`
 3. `เมื่อเข้ามาหน้า Add Installment (กรอกมูลการผ่อน) จะมีฟอร์มให้ผู้ใช้งานกรอกข้อมูลการผ่อนและเมื่อผู้ใช้งานกรอกข้อมูลเสร็จสื้นจะสามารถยืนยันข้อมูล เพื่อทำการบันทึกข้อมูลได้`
 4. `เมื่อผู้ใช้งานยืนยันบันทึกข้อมูลจะทำการเปลี่ยนหน้าไปหน้า Installment(รายการผ่อน) เพื่อแสดงข้อมูลการผ่อนที่มีอยู่และข้อมูลการผ่อนที่เพิ่มเข้าไป`

โดยจะประกอบไปด้วย 3 หน้า ดังนี้
##  Dashboard Page
 * เป็นหน้าหลักของแอพพลิเคชั่นที่จะแแสดงข้อมูลของ รายการผ่อน, ข้อมูลรายรับรายจ่าย และรายการข้อมูลดอกเบี้ยของธนาคารต่างๆ และมี Navigation Bar ในการไปหน้าต่างๆ คือ Installment (รายการผ่อน), Accounting (รายรับรายจ่าย) และ Interest (รายการดอกเบี้ย) โดยสามารถ Click Tab จาก Navigation Bar เพื่อเข้าไปสู่หน้าที่ต้องการ
<img src="https://cdn.discordapp.com/attachments/936914602225172501/937250836172640326/Dashboard.jpg" alt="" />

##  Installment (รายการผ่อน)
 * ภายในหน้ารายการผ่อนจะเป็นหน้าที่มีข้อมูลรายละเอียดการผ่อนที่เคยบันทึกไว้อย่างเช่น ข้อมูลรายการผ่อนรถ และจะมีปุ่มกดเพิ่มรายการผ่อนจากหน้ารายการผ่อนไปยังหน้า Add Installment (กรอกมูลการผ่อน) เพื่อเพิ่มข้อมูลการผ่อน
<img src="https://cdn.discordapp.com/attachments/936914602225172501/937250836998930433/6ed65a103d62ef63.jpg" alt="" />

##  Add Installment (กรอกมูลการผ่อน)
 * เป็นหน้าที่มีฟอร์มให้กรอกเพื่อต้องการข้อมูลของรายการผ่อนใหม่ที่จะบันทึกเข้ามา และโดยจะมีปุ่มยืนยันข้อมูลเพื่อทำการยืนยันในการบันทึกข้อมูล
<img src="https://cdn.discordapp.com/attachments/936914602225172501/937250836520792064/a1e4eecc06c4b8d3.jpg" alt=""/>

## UI Flow
<img src="https://cdn.discordapp.com/attachments/936914602225172501/937257352585961532/unknown.png" alt=""/>

## Acceptance Test
[Aceptance Tests Link](https://docs.google.com/spreadsheets/d/1QAiOGJUl67q9giR7Mqzv42AXN6wt5dhEhMbgH5-aGP4/edit?usp=sharing)




## Technical
- ### Frontend
    <img src="https://cdn.discordapp.com/attachments/936914602225172501/936914619606368266/unknown.png" alt="" />

 1. `Design UI` ออกแบบหน้ารายการผ่อน และหน้ากรอกข้อมูลการผ่อน ด้วยการใช้ Figma
 2. `Develop` จะใช้ NextJS และความรู้ Javascript, CSS ในการสร้างหน้า Pages และ Compoents โดยมีการดึงข้อมูลจาก Backend ผ่าน Axios 
 3. `Test` ทดสอบการทำงานจาก Acceptance Tests
 4. `Deploy` การ Deploy จะใช้ Docker ในการให้หน้ารายการผ่อน และหน้ากรอกข้อมูลการผ่อน ทำงานบน AWS
- ### Backend
    <img src="https://cdn.discordapp.com/attachments/936914602225172501/936917892841218048/unknown.png" alt=""  />

 1. `Design API` ออกแบบ API ในการจัดการข้อมูลของ รายการผ่อน ตามหลัก CRUD คือ Create, Read, Update, Delete และ มีการกำหนด Endpoint, รูปแบบการ Request โดยกำหนด API Method GET, POST, PUT, DELETE  และรูปแบบการ Response ในรูปแบบของ JSON  ของ API ในการทำ Request
 2. `Develop` จะใช้ NodeJS ในการสร้างและการทำงานของ API
 3. `Test` ทดสอบการ Request และ Response ของ API ว่าเป็นไปอย่างที่ออกแบบหรือไม่
 4. `Deploy` การ Deploy จะใช้ Docker ให้ API ทำงานบน AWS
## Database
<img src="https://cdn.discordapp.com/attachments/931911326618488883/934530469876338759/unknown.png" alt=""  height="450"/>