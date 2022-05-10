# [Project Management ของโปรเจค](https://github.com/Nutchayaporn/Midterm-dev-tool-62070059/projects/1)
# การรันต่างๆ

1. clone project `https://github.com/Nutchayaporn/Midterm-dev-tool-62070059.git`
1.  คำสั่ง `docker compose up -d`
1.  ไปที่ [http://localhost:3001/](http://localhost:3001/)
1.  ไปที่ [http://localhost:9090/](http://localhost:9090/)

# User flow
![2022-05-10 (5)](https://user-images.githubusercontent.com/54405491/167570468-4c316bfe-30ec-4b59-8f66-9b7db7bf026d.png)
* ผู้ใช้จะทำการเข้าสู่หน้าประกาศรายละเอียดการจองวัคซีน 
* จากนั้นจะไปยังหน้าการกรอกหมายเลขโทรศัพท์เพื่อรับ OTP เพื่อลงทะเบียน 
* และเมื่อยืนยัน OTP สำเร็จจะไปยังหน้าการกรอกรายละเอียดข้อมูลส่วนตัว



# UI flow
![2022-05-10 (6)](https://user-images.githubusercontent.com/54405491/167570556-beea4dd3-7e1f-447e-a342-05266fc93f2d.png)
เมื่อผู้ใช้ต้องการลงทะเบียนรับวัคซีนโควิด 19 โดย เอไอเอสมีขั้นตอนการดำเนินงานดังนี้
* อ่านเงื่อนไข รายละเอียด และข้อบังคับของการลงทะเบียนรับวัคซีนและกดปุ่ม `ลงทะเบียน` 
* กรอกหมายเลขโทรศัพท์เพื่อขอ `รับรหัส OTP` เพื่อยืนยันตัวตน
* กรอกหมายเลข OTP ที่ได้รับ
* เมื่อกรอกรหัส OTP สำเร็จจะนำไปสู่หน้าถัดไปคือ หน้ากรอกรายละเอียดส่วนตัว
* เมื่อกรอกข้อมูลสำเร็จกดลงทะเบียน `ลงทะเบียน` จะเป็นการลงทะเบียนสำเร็จ

# Acceptance Tests
[กดที่นี้](https://docs.google.com/spreadsheets/d/1xfgrhqyUyXf8_5j22c1vIt0t4QFIrkpLDV81GnsWosA/edit?usp=sharing)

