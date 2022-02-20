# Deployment on target server
ทำการ Deploy Web App ผ่าน Heroku https://bbp-web-dev.herokuapp.com/accounting/ 

[ หมายเหตุ : ระบบloginยังใช้งานได้แค่ผู้พัฒนา เพราะขอบเขตที่ใช้ในการเข้าถึงข้อมูลยังอนุญาติให้ใช้ได้แค่emailของผู้พัฒนา ]
## Heroku
<img src="https://user-images.githubusercontent.com/80274964/154847779-5c128dee-06fa-45f9-9206-92b25e1ebda2.png%22/%3E">

Heroku เป็นแพลตฟอร์มที่เป็นบริการที่ปรับใช้แอพบนคลาวด์ แพลตฟอร์มดังกล่าวรองรับแอปที่สร้างโดยภาษาการเขียนโปรแกรมหลายภาษา เช่น Node.js, Ruby, Java, PHP, Python, Go, Scala และ Clojure อย่างเป็นทางการ นอกจากนี้ยังรองรับภาษาอื่นๆ (เช่น R Shiny) ผ่านการใช้ buildpack ของบริษัทอื่น
* ข้อดีของการใช้ Heroku คือ ออกแบบระบบมาให้ใช้ร่วมกับ Developer Tools และ Workflow สมัยใหม่ ที่เป็นที่นิยมในปัจจุบัน โดยไม่ต้องเปลี่ยนแปลงการทำงาน และเพิ่มงานที่ไม่จำเป็น และเราสามารถเลือก Plan ได้อย่างยืดหยุ่น เริ่มตั้งแต่ Free Plan ที่สามารถใช้พัฒนา App เล็ก ๆ ไปจนถึง Enterprise

## เหตุผลที่เลือก

1. Digital Ocean เป็นเอ็นจิ้นคลาวด์ที่สมบูรณ์อย่างแท้จริง ซึ่งรวมถึงเวอร์ชวลแมชชีน, Kubernetes, เอ็นจิ้นแอป, ที่เก็บข้อมูล, ฐานข้อมูล และอีกมากมาย
2. App Engine ของพวกเขานั้นง่ายมาก ประหยัด ปรับขนาดได้ และปรับเปลี่ยนได้สำหรับเว็บ, API ส่วนที่เหลือ และการพัฒนาซอฟต์แวร์ 
3. ความน่าเชื่อถืออยู่ในระดับสูงสุด

## ข้อดีของ DigitalOcean
1. คุณภาพของเซิร์ฟเวอร์ดีมาก
2. การสำรองข้อมูลแบบDroplet(อินสแตนซ์คลาวด์)นั้นเปิดใช้งานได้ง่าย
3. ราคาไม่แพง
4. เอกสารและบทช่วยสอนนั้นเข้าใจง่าย

## ขั้นตอนในการ Deploy
1. ทำการสร้าง DigitalOcean Application
## <img src="https://www.somkiat.cc/wp-content/uploads/2020/11/image-8.png" width="20%">

2. ทำการเชื่อมต่อกับ Repository ใน GitHub โดยใน repository คือระบบงานที่จะทำการ deploy ไปยัง DigitalOcean App Platform ดังนั้นต้องทำการ push code ของระบบไปยัง GitHub ก่อน และเลือก Repository ที่ต้องการใช้งาน
<img src="https://www.somkiat.cc/wp-content/uploads/2020/11/image-9.png" width="30%">
 

## <img src="https://www.somkiat.cc/wp-content/uploads/2020/11/image-10.png" width="30%">

3. ทำการเลือก Region และ Branch ที่ต้องการ deploy มีเพียง 3 ประเทศเท่านั้น ที่สำคัญเราสามารถเลือกได้ว่า จะให้ auto-deploy เมื่อ code เปลี่ยนแปลงหรือไม่อีกด้วย จากนั้นจะตรวจสอบเจอว่า เป็น Application แบบไหน รวมทั้งสามารถเลือก Database ได้อีกด้วย
<img src="https://www.somkiat.cc/wp-content/uploads/2020/11/image-11.png" width="30%">

## <img src="https://www.somkiat.cc/wp-content/uploads/2020/11/image-12.png" width="30%">

4. เลือก Plan สำหรับ server
## <img src="https://www.somkiat.cc/wp-content/uploads/2020/11/image-15-768x487.png" width="50%">


5. ทำการ deploy ระบบงาน
<img src="https://www.somkiat.cc/wp-content/uploads/2020/11/image-14-768x326.png" width="50%">

## <img src="https://www.somkiat.cc/wp-content/uploads/2020/11/image-13-768x247.png" width="50%">