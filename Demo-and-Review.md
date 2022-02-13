### Link to demo 

https://swdev-bbp-plus-client-elfmq.ondigitalocean.app/accounting/

## 1) Dashboard Page
> เมื่อผู้ใช้งานเข้าสู่หน้า Dashboard ที่เป็นหน้าหลักของแอพพลิเคชั่น ผู้ใช้งาน Click Tab Accounting (รายรับรายจ่าย) จาก Navigation Bar ของหน้า Dashboard จะเข้าไปสู่หน้าของข้อมูลรายรับ-รายจ่าย
<img src="https://media.discordapp.net/attachments/936914602225172501/942436760623931452/unknown.png?width=1191&height=670" />

## 2) Accounting (รายรับรายจ่าย)
>ในหน้ารายรับรายจ่ายก็จะแสดงกราฟและรายการของรายรับรายจ่ายซึ่งสามารถเพิ่มข้อมูลได้
<img src="https://cdn.discordapp.com/attachments/936914602225172501/942436622698430474/unknown.png">

> เมื่อเข้ามาสู่หน้า Accounting จะยังไม่มีรายการข้อมูลใดๆผู้ใช้ต้องเข้าสู่ระบบก่อน 

<img src="https://cdn.discordapp.com/attachments/936914602225172501/942436844442886144/unknown.png">

<img src="https://cdn.discordapp.com/attachments/936914602225172501/942439544681279578/unknown.png">

<img src="https://cdn.discordapp.com/attachments/936914602225172501/942440456585896026/unknown.png">

> เมื่อผู้ใช้เข้าสู่ระบบแล้ว ระบบจะดึงข้อมูลรายรับรายจ่ายตาม email ที่ได้ login มาแสดงและสามารถกดปุ่มดึงข้อมูลการจ่ายเงินจาก email ได้

<img src="https://cdn.discordapp.com/attachments/936914602225172501/942440631375106088/unknown.png">

> ผู้ใข้สามารถบันทึกข้อมูลรายรับ รายจ่าย ด้วยตนเองโดยเมื่อกรอกข้อมูลสำเร็จ ระบบจะทำการบันทึกไปยังฐานข้อมูล



## Review
1. ระบบ Login ตอนนี้ยังใช้ได้แค่ email ที่กำหนดในการทดสอบและยังมีปัญหาเมื่อ deploy สู่ server ทำให้การ login มีปัญหา
2. การดึงข้อมูลการชำระเงินจาก email ดึงได้แค่เฉพาะ email ของธนาคารกรุงไทยและยังไม่สมบูรณ์
3. ตัวเว็บเมื่อมีการเพิ่มหรือดึงข้อมูล หน้าเว็บไม่ได้แสดงผลแบบ Realtime ยังต้องรีเฟรชหน้าเว็บใหม่
4. ตัวกราฟยังแสดงผลโดยใช้ข้อมูล mockup อยู่และยังไม่มีการ sort หรือ filter ข้อมูลที่สมบูรณ์
