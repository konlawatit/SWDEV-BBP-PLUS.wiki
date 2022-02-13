# Commit message format
## Commit Type ที่ทีมนำมาใช้
| Commit Type | Pattern | Description | Example|
| ------ | ------ | ------ | ------ |
| UI | (Type)Title | ใช้สำหรับการจัดการที่เกี่ยวข้องกับ UI ทั้งหมด | [UI] create login form |
| FIX | (Type)Title | ใช้สำหรับแก้ไข Bug หรือแก้ไขตาม spec ใหม่ | [FIX] fix bug login form |
| REFACTOR | (Type)Title | ใช้เมื่อมีการปรับปรุง Code เก่าที่เคยเขียนไว้แล้วให้ดียิ่งขึ้น | [REFACTOR] refactor code login form |
| CHORE | (Type)Title | ใช้สำหรับการจัดการเล็กๆเหมือนงานบ้านเช่น เปลี่ยนชื่อตัวแปร, เปลี่ยนชื่อ page | [CHORE] change variable in login form |
| LOGIC | (Type)Title | ใช้สำหรับการจัดการเกี่ยวกับด้าน logic ต่างๆฟังก์ชันต่างๆ | [LOGIC] create new function in login form |
| DESC | (Type)Title | ใช้เมื่อใน commit นั้นมีการทำหลายๆอย่างรวมกันซึ่งอาจระบุไม่ได้แน่ชัดว่าอยู่ใน type ไหนและจะลงรายละเอียดใน commit description เพิ่มเติม | [DESC] create new function, change features to new spec and refactor some code |

# Collaboration with Branch strategy
## Branching Strategy
> เป็นรูปแบบการแยก Branch ต่างๆที่ทีมตกลงกันเพื่อให้เกิดความเข้าใจตรงกันว่า Branch ไหนใช้ทำอะไรเพื่อให้สอดคล้องกับการทำงาน

## Permanent Branch
โดยใน Project ของทีมเราจะใช้เป็น 3 Branch หลักๆด้วยกันคือ
1. `main` 
เป็น Production Branch หรือ Branch หลักที่ใช้ในเก็บ Code ที่เสถียรและสมบูรณ์ไว้ที่นี่โดยหลังจากที่พัฒนา Code และผ่านการทดสอบมาแล้วใน Branch develop อาจกำหนดเป็นเวอร์ชั่นเช่น 1.0.0 หรือ 2.1.0
2. `develop`
เป็น Branch หลักที่ใช้ในการทำงานของทีมเมื่อผ่านการทดสอบเรียบร้อยจึงจะทำการเปิด Pull request เพื่อที่จะ merge เข้าสู่ main
3. `features/name-of-feature`
เป็น Branch ที่เป็น Directory หลักรวม feature ต่างๆซึ่งจะแยกย่อยออกไปเป็น Branch ย่อยๆตามแต่ละ feature โดยจะทำงานที่ Branch ย่อยเหล่านั้นโดยจะอยู่ในกรอบของ feature นั้นๆ และต้องทำการทดสอบก่อนที่จะทำการเปิด Pull request เพื่อที่จะ merge เข้าสู่ develop ต่อไป

## หลักการตั้งชื่อ Branch
- ตั้งชื่อโดยขึ้นด้วย features/
- ตามด้วยชื่อของ feature นั้นเป็นภาษาอังกฤษเชื่อมคำด้วย `-`
- เช่น `features/add-installment`,`features/view-interest-rate`

## หลักการทำงาน
- ทำงานตามกรอบของ Branch ย่อยแต่ละ feature อาจมีการสร้าง temporary branch แยกเพิ่มและลบทิ้งเมื่อ merge แล้ว
- สอดคล้องกับ Commit message เช่น `[UI]...` ใน `features/login` ทีมก็จะเข้าใจตรงกันว่าทำ ... เกี่ยวกับ UI ในส่วนของ login feature
- ขั้นตอนการทำงาน
    - ทำใน `features/name-of-feature`  เสร็จ 1 featureเปิด `Pull Request` เพื่อ merge เข้าสู่ `develop`
    - เมื่อทดสอบใน `develop` มีความเสถียรสมบูรณ์แล้ว เปิด `Pull Request` เพื่อ merge เข้าสู่ `main`
    - ตัว Code ที่สมบูรณ์ก็จะอยู่ใน `main branch`
    - แต่ละ `Pull Request` จะต้องให้คนในทีมอย่างน้อย 3 คน Review เมื่อตกลงร่วมกันแล้วถึง `merge`

# Pull Requests
  * Pull Request เรียกสั้นๆอีกอย่างว่า PR เป็นหนึ่งในช่องทางที่จะสื่อสารกับคนภายในทีมได้ว่า โค้ดจาก Feature branch ที่เราจะเอาขึ้นนั้นมีการเปลี่ยนแปลง อะไรบ้าง และยังเป็นช่องทางที่เอาไว้สำหรับสนทนากันระหว่าง Reviewers (ผู้ตรวจสอบ) และ Author (ผู้สร้าง PR) 
##  ข้อดีของ Pull Requests
* ช่วยดูจุดบกพร่อง และข้อควรระวังการเขียน Code
* ในระยะยาว ทิศทางการเขียนเป็นไปตาม Team ซึ่งจะมีผลดีมาก หาก Team นั้นมีขนาดที่ใหญ่ และเขียน Code ตามรูปแบบเดียวกัน และยังส่งผลดีต่อบริษัทด้วย เมื่อภายใน Team มีคนที่เข้า-ออก แน่นอนว่าหากจะง่ายๆมาก ใช้เวลาในการปรับตัวน้อย
* มีตาช่วยดูมากขึ้น ความผิดพลาดจากการเขียน Code ก็น้อยลงไปด้วย
## วิธีการทำ Pull Request
1. กดปุ่มnew pull request

![https://lh3.googleusercontent.com/-TB9fgNxE0uY/VoteKYXrZ0I/AAAAAAAAWX8/1sQOaIcQP7g/s640-Ic42/Screen%252520Shot%2525202016-01-05%252520at%25252012.53.10.png](https://lh3.googleusercontent.com/-TB9fgNxE0uY/VoteKYXrZ0I/AAAAAAAAWX8/1sQOaIcQP7g/s640-Ic42/Screen%252520Shot%2525202016-01-05%252520at%25252012.53.10.png)

2. เมื่อกด pull request แล้ว GitHub จะให้เราเลือกว่าต้องการ Merge โค้ดจาก repository และ branch ไปยัง repository และ branchของโปรเจคเรา

![https://lh3.googleusercontent.com/-qHIeubNSp2c/VoteK1xduiI/AAAAAAAAWX8/ZWBWBXAQdS0/s640-Ic42/Screen%252520Shot%2525202016-01-05%252520at%25252012.56.24.png](https://lh3.googleusercontent.com/-qHIeubNSp2c/VoteK1xduiI/AAAAAAAAWX8/ZWBWBXAQdS0/s640-Ic42/Screen%252520Shot%2525202016-01-05%252520at%25252012.56.24.png)

3. เขียนว่าเราแก้อะไรไปแล้วบ้างหลังจากนั้นเจ้าของงานจะตอบกลับมาหากมีการแก้ไข หรือไม่ก็ Merge ของเราไปเลยถ้างานดีแล้ว

![https://miro.medium.com/max/1400/0*QYC0oBWY_GCFrvhS.png](https://miro.medium.com/max/1400/0*QYC0oBWY_GCFrvhS.png)



