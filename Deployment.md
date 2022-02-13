# [DigitalOcean](https://www.digitalocean.com/?refcode=e8a7842ff717)

<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/f/ff/DigitalOcean_logo.svg/1200px-DigitalOcean_logo.svg.png" alt="" width="50%"/>

DigitalOcean คือผู้ให้บริการ Cloud server ระดับต้นๆ โดยถูกออกแบบมาเพื่อให้ Developer ใช้งานได้อย่างสะดวกและง่ายดาย ด้วยจุดเด่นในด้านความเร็วในการตั้งเซิร์ฟเวอร์เพียงไม่กี่อึดใจ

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