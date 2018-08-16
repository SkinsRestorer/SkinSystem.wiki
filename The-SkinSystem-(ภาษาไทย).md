# The SkinSystem

## การติดตั้งระบบ

### ความต้องการ
- [SkinsRestorer](https://www.spigotmc.org/resources/skinsrestorer.2124/)
- [AuthMe](https://www.spigotmc.org/resources/authmereloaded.6269/) (หากต้องการใช้)
- WebServer
- Database

### วิธีการติดตั้ง:
1. ทำการดาวน์โหลด **The SkinSystem** จากหน้า [release page](https://github.com/riflowth/SkinSystem/releases) สำหรับผู้ที่ต้องการใช้เลย หรือจะทำการ [clone](https://github.com/riflowth/SkinSystem) ก็ได้
    - **สำคัญ** แนะนำให้ดาวน์โหลดเวอร์ชั่นล่าสุด เพื่อใช้ feature ล่าสุดและ bug ที่น้อยที่สุด
2. นำโฟลเดอร์ **`skinsystem`** ลงใน web-root
   - เช่น `htdocs`, `www`, `wwwroot`, `public_html` ขึ้นอยู่กับโปรแกรมที่ใช้เปิดเว็บไซต์
3. เปิดระบบ MySQL ใน plugin **[SkinsRestorer](https://www.spigotmc.org/resources/skinsrestorer.2124/)** โดยเข้าไปตั้งค่าที่ `minecraftserver/plugins/SkinRestorer/config.yml` ค้นหาส่วนที่เหมือนกับด้านล่างนี้และทำการตั้งค่า `Enabled: true` ที่เหลือส่วนอื่นๆตั้งค่าให้ถูกต้อง

```YML
MySQL:
  Enabled: true
  Host: localhost
  Port: 3306
  Database: skinsrestorer
  SkinTable: Skins
  PlayerTable: Players
  Username: root
  Password: ''
```
* **สำคัญ** หาก MySQL ของคุณไม่มีรหัสผ่านให้ใส่ `''` ตามด้านบนนี้

4. หลังจากที่นำโฟรเดอร์ **`skinsystem`** ลงใน web-root ให้ทำการเข้าเว็บไซต์ คุณจะเจอกับระบบการติดตั้งให้กรอกข้อมูลให้ถูกต้อง

<p align="center">
  <img src="https://i.imgur.com/mLYt2p8.jpg" width="500" title="The SkinSystem">
</p>
<p align="center">
  <img src="https://i.imgur.com/AsrGEIY.jpg" width="500" title="The SkinSystem">
</p>
<p align="center">
  <img src="https://i.imgur.com/zwUkJvz.jpg" width="500" title="The SkinSystem">
</p>
<p align="center">
  <img src="https://i.imgur.com/M7Z4kej.jpg" width="500" title="The SkinSystem">
</p>

* **สำคัญ** สามารถทำการเปลี่ยนการตั้งค่าทีหลังที่ `skinsystem/lib/config.nogit.php`

5. หลังจากทำการติดตั้งสำเร็จสามารถใช้งานได้ในทันที ขอให้โชคดี :smiley:

## การบริจาค
หากท่านต้องการบริจาคเพื่อสนับสนุนผู้พัฒนาสามารถบริจาคได้ที่
* [PayPal](https://www.paypal.me/wheprakhone)
* **TrueWallet** 0981480128

**สำคัญ** หลังจากที่ท่านทำการบริจาค รายชื่อของท่านจะถูกระบุบนหน้า README ขอบคุณครับ