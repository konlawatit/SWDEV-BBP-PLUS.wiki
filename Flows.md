# Flows

***
# 1. Flow เพิ่มรายการผ่อน
## User Flow
<img src="https://www.viewhotels.jp/ryogoku/wp-content/uploads/sites/9/2020/03/test-img.jpg" alt="" width="400" height="200"/>

## UI Flow
<img src="https://www.viewhotels.jp/ryogoku/wp-content/uploads/sites/9/2020/03/test-img.jpg" alt="" width="400" height="200"/>

## Acceptance Test
| Case No. | Case Name | Input ประเภทของสินทรัพย์ที่ผ่อน ( บ้าน, รถ ) | Input ราคาสินทรัพย์ ( > 0 ) | Input เงินดาวน์ % ( 1-100 ) | Input จำนวนปีที่ผ่อน ( > 0 ) | Input ดอกเบี้ย % ( 1-100 ) | Expected Result |
| ------ | ------ | ------ | ------ | ------ | ------ | ------ | ------- |
| 1 | เพิ่มรายการผ่อนสำเร็จ | บ้าน | 1,200,000 | 30% | 6 | 2.8 | แสดงผลรายละเอียดของรายการผ่อนที่เพิ่งเพิ่มเข้า |
| 2 | เพิ่มรายการผ่อนสำเร็จ | รถ | 1,200,000 | 30% | 6 | 2.8 | แสดงผลรายละเอียดของรายการผ่อนที่เพิ่งเพิ่มเข้า |
| 3 | เพิ่มรายการผ่อนไม่สำเร็จ |  | 1,200,000 | 30% | 6 | 2.8 | แสดงข้อความว่าผู้ใช้ยังไม่ได้เลือกประเภทของการผ่อน |
| 4 | เพิ่มรายการผ่อนไม่สำเร็จ | บ้าน |  | 30% | 6 | 2.8 | แสดงข้อความว่าผู้ใช้ยังไม่ได้เลือกประเภทของการผ่อน |
| 5 | เพิ่มรายการผ่อนไม่สำเร็จ | บ้าน | 1,200,000 |  | -1 | 2.8 | แสดงข้อความว่าผู้ใช้ยังไม่ได้เลือกประเภทของการผ่อน |


## Technical

## Database

***
# 2. Flow บันทึกข้อมูลรายรับ-รายจ่าย
## User Flow
<img src="https://www.viewhotels.jp/ryogoku/wp-content/uploads/sites/9/2020/03/test-img.jpg" alt="" width="400" height="200"/>

## UI Flow
<img src="https://www.viewhotels.jp/ryogoku/wp-content/uploads/sites/9/2020/03/test-img.jpg" alt="" width="400" height="200"/>

## Acceptance Test

## Technical

## Database

***
# 3. Flow ดูรายการดอกเบี้ยของธนาคารต่างๆ
## User Flow
<img src="https://www.viewhotels.jp/ryogoku/wp-content/uploads/sites/9/2020/03/test-img.jpg" alt="" width="400" height="200"/>

## UI Flow
<img src="https://www.viewhotels.jp/ryogoku/wp-content/uploads/sites/9/2020/03/test-img.jpg" alt="" width="400" height="200"/>

## Acceptance Test
| Case No. | Case Name | Case Description | Input เลือกธนาคาร | Expected result |
| ------ | ------ | ------ | ------ | ------ |
| 1 | ดูรายการดอกเบี้ยสำเร็จ | กดเลือกธนาคารที่ต้องการดูข้อมูลรายการดอกเบี้ย | กดเลือกธนาคาร | ไปยังหน้าข้อมูลดอกเบี้ยของธนาคารที่ต้องการ |

## Technical

## Database

***
