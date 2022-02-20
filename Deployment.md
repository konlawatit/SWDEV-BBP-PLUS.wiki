# Deployment on target server
ทำการ Deploy Web App ผ่าน Heroku https://bbp-web-dev.herokuapp.com/accounting/ 

[ หมายเหตุ : ระบบloginยังใช้งานได้แค่ผู้พัฒนา เพราะขอบเขตที่ใช้ในการเข้าถึงข้อมูลยังอนุญาติให้ใช้ได้แค่emailของผู้พัฒนา ]
## Heroku
<img src="https://user-images.githubusercontent.com/80274964/154847779-5c128dee-06fa-45f9-9206-92b25e1ebda2.png">

Heroku เป็นแพลตฟอร์มที่เป็นบริการที่ปรับใช้แอพบนคลาวด์ แพลตฟอร์มดังกล่าวรองรับแอปที่สร้างโดยภาษาการเขียนโปรแกรมหลายภาษา เช่น Node.js, Ruby, Java, PHP, Python, Go, Scala และ Clojure อย่างเป็นทางการ นอกจากนี้ยังรองรับภาษาอื่นๆ (เช่น R Shiny) ผ่านการใช้ buildpack ของบริษัทอื่น
* ข้อดีของการใช้ Heroku คือ ออกแบบระบบมาให้ใช้ร่วมกับ Developer Tools และ Workflow สมัยใหม่ ที่เป็นที่นิยมในปัจจุบัน โดยไม่ต้องเปลี่ยนแปลงการทำงาน และเพิ่มงานที่ไม่จำเป็น และเราสามารถเลือก Plan ได้อย่างยืดหยุ่น เริ่มตั้งแต่ Free Plan ที่สามารถใช้พัฒนา App เล็ก ๆ ไปจนถึง Enterprise