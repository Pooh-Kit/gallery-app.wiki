# ODP-747 — คู่มือทดสอบสถิติขนส่ง Premium (สำหรับ QA)

เทส 2 ข้อ: **สถิติการส่งขนส่ง Premium** และ **log monitor ขนส่ง Premium**
ขนส่งที่เพิ่มใหม่: Flash Premium, SPX Premium, ปณ Premium

---

## ทำไมต้องมีปุ่ม

batch 2 ตัวนี้ปกติรันเองบน production เท่านั้น (สถิติพัสดุตี 3, log monitor ตี 4)
บน dev มันไม่รันเลย ถ้าไม่มีปุ่มจะเทสได้ก็ต่อเมื่อของขึ้น production แล้ว ซึ่งสายเกินไป

เลยเพิ่มปุ่มไว้ที่ **หน้า "ภาพรวมระบบ" (dashboard) ของ backoffice**
เป็นกล่องสีเหลืองชื่อ **"เครื่องมือ QA (เฉพาะ dev)"** อยู่ใต้หัวข้อหน้า

> **ไม่เห็นกล่องสีเหลือง?** แปลว่า environment นั้นไม่ได้เปิดไว้
> (production จะไม่เห็นตลอด) แจ้ง dev ตรวจ config ให้

---

## 2 ปุ่มนี้ต่างกันยังไง

สำคัญมาก เพราะเงื่อนไขข้อมูลไม่เหมือนกัน กดผิดตัวจะได้ 0 แล้วเข้าใจผิดว่าพัง

| | รันสถิติพัสดุ | รัน log monitor |
|---|---|---|
| ดู field | `generateBillTime` | `pickupTime` |
| เช็ค status | ต้องเป็น SENT / COMPLETED / REJECT | **ไม่เช็ค status** |
| เลือกวันได้ | ได้ | ไม่ได้ (เมื่อวานเสมอ) |
| ใช้เวลา | ~2 นาที | ~15 วินาที |

ทั้งสองตัวไม่เกี่ยวกัน รันตัวไหนก่อนก็ได้
กดซ้ำได้ ข้อมูลจะถูกคำนวณใหม่ทับของเดิม ไม่ใช่บวกเพิ่ม

---

# เตรียมข้อมูลทดสอบ

ต้องมีออเดอร์ Premium อยู่จริงก่อน ไม่งั้นกดปุ่มไปก็ได้ 0 ทุกช่อง

## ออเดอร์ที่ต้องมี — รวม 9 ใบ

| ขนส่ง | จำนวน | ไว้ทำอะไร |
|---|---:|---|
| Flash Premium | 3 | ตัวที่จะเทส |
| SPX Premium | 2 | ตัวที่จะเทส |
| ปณ Premium | 2 | ตัวที่จะเทส |
| **Flash ปกติ** | **2** | **ตัวควบคุม — ห้ามลืม ใช้จับบั๊กนับซ้ำ** |

**Flash ปกติ 2 ใบสำคัญที่สุด** เพราะบั๊กที่กลัวคือ Flash Premium ถูกนับรวมเข้า Flash ปกติด้วย
ถ้าไม่มีตัวควบคุมจะจับไม่ได้เลย

## วันที่ของออเดอร์

ทั้ง 9 ใบต้องมี 2 field นี้เป็น **เมื่อวาน** และ status เป็น **SENT**

- `pickupTime` — log monitor ใช้ตัวนี้
- `generateBillTime` — สถิติพัสดุใช้ตัวนี้

สร้างออเดอร์ผ่านหน้าเว็บจะได้วันที่เป็น **วันนี้** ซึ่งจะไม่ถูกนับ
ต้องให้ dev ยิงคำสั่งแก้วันที่ให้ หรือใช้คำสั่งข้างล่างสร้างทีเดียวจบ

## คำสั่งสร้างออเดอร์ทดสอบ (ให้ dev ยิงใน mongosh)

```js
const SHOP = ObjectId('611d2be676399311d2ec1699');   // ร้าน dev ที่ creditType ไม่ใช่ CHANNEL

const C = {
  FLASH_PREMIUM : ObjectId('6903c1f0b27e7c53b3c17200'),
  SPX_PREMIUM   : ObjectId('6903c1f0b27e7c53b3c17201'),
  TPOST_PREMIUM : ObjectId('6903c1f0b27e7c53b3c17202'),
  FLASH         : ObjectId('616a5b5a7d33520401450d9f'),
};

const yst = new Date();
yst.setDate(yst.getDate() - 1);
yst.setHours(12, 0, 0, 0);          // เที่ยงวันเมื่อวาน กันปัญหา timezone

const mk = (courier, i) => ({
  _id: new ObjectId(),
  shopId: SHOP,
  courier: courier,
  pickupTime: yst,                  // log monitor ใช้
  generateBillTime: yst,            // สถิติพัสดุใช้
  status: 'SENT',
  marketplaceOrder: false,          // ห้ามเป็น true ไม่งั้นถูกกรองทิ้ง
  merchantShipmentFee: 0,
  reference: 'ODP747-TEST-' + i,
  cost: 0,
  createdAt: yst,
  updatedAt: yst,
});

let i = 0, docs = [];
for (let n = 0; n < 3; n++) docs.push(mk(C.FLASH_PREMIUM, ++i));
for (let n = 0; n < 2; n++) docs.push(mk(C.SPX_PREMIUM,   ++i));
for (let n = 0; n < 2; n++) docs.push(mk(C.TPOST_PREMIUM, ++i));
for (let n = 0; n < 2; n++) docs.push(mk(C.FLASH,         ++i));

db.orders.insertMany(docs);
print('สร้างแล้ว ' + docs.length + ' ใบ | pickupTime = ' + yst.toISOString());
```

## เช็คว่าเข้าครบก่อนกดปุ่ม

```js
db.orders.aggregate([
  { $match: { reference: /^ODP747-TEST-/ } },
  { $group: { _id: '$courier', count: { $sum: 1 } } }
]);
```

ต้องได้ `…7200` = 3, `…7201` = 2, `…7202` = 2, `…0d9f` = 2

---

# ข้อ 2 — สถิติการส่งขนส่ง Premium

เช็คว่าสถิติพัสดุรายร้านแยกยอด Premium ออกมาถูก

## ขั้นตอน

1. เข้าหน้า **ภาพรวมระบบ** ของ backoffice บน dev
2. ที่กล่องเหลือง เลือก **วันที่ข้อมูล (parcel)** เป็น **เมื่อวาน**
3. กดปุ่ม **รันสถิติพัสดุ** แล้วรอ **~2 นาที**
   ปุ่มจะหมุนค้างไว้ อันนี้ปกติ ไม่ใช่ค้าง
4. ขึ้นข้อความเขียว **"รัน batch สำเร็จ"** = จบแล้ว
5. ให้ dev ยิงคำสั่งข้างล่างเช็คตัวเลข

## คำสั่งเช็คผล

```js
const d = db['parcel-shops'].findOne(
  { shopId: ObjectId('611d2be676399311d2ec1699') },
  {}, { sort: { _id: -1 } }
);
if (!d) { print('ยังไม่มีข้อมูล — batch ยังไม่จบ หรือยังไม่ได้กดปุ่ม'); }
else {
  print('วันที่ : ' + d.currentDate);
  print('Flash Premium : ' + d.courier.flashPremiumTotal        + '   (ต้องได้ 3)');
  print('SPX Premium   : ' + d.courier.spxPremiumTotal          + '   (ต้องได้ 2)');
  print('ปณ Premium    : ' + d.courier.thailandPostPremiumTotal + '   (ต้องได้ 2)');
  print('Flash ปกติ     : ' + d.courier.flashTotal              + '   (ต้องได้ 2 ไม่ใช่ 5)');
  print('รวม           : ' + d.total                            + '   (ต้องได้ 9)');
}
```

## ผลที่ต้องได้

| ช่อง | ค่าที่ถูก | ถ้าไม่ตรงแปลว่า |
|---|---:|---|
| `flashPremiumTotal` | 3 | นับ Flash Premium ผิด |
| `spxPremiumTotal` | 2 | นับ SPX Premium ผิด |
| `thailandPostPremiumTotal` | 2 | นับ ปณ Premium ผิด |
| **`flashTotal`** | **2** | **ถ้าได้ 5 = Flash Premium ถูกนับซ้ำเข้า Flash ปกติ → บั๊ก** |
| `total` | 9 | มีใบหายหรือนับเกิน |

**ข้อที่ต้องดูให้ดีที่สุดคือ `flashTotal` = 2**
ถ้าขึ้น 5 แปลว่ายอด Premium ไปบวกทับยอดขนส่งปกติ ซึ่งจะทำให้รายงานทั้งระบบผิด

---

# ข้อ 3 — Log monitor ขนส่ง Premium

เช็คว่า dashboard log monitor แยกยอด Premium ออกมาถูก

## ขั้นตอน

1. ที่กล่องเหลืองหน้าเดิม กดปุ่ม **รัน log monitor (เมื่อวาน)**
2. รอ **~15 วินาที** จนขึ้นข้อความเขียว
3. ให้ dev ยิงคำสั่งข้างล่างเช็คตัวเลข

> **ปุ่มนี้เลือกวันไม่ได้** คิดจาก "เมื่อวาน" เสมอ ต่างจากปุ่มสถิติพัสดุ
> ฉะนั้นออเดอร์ทดสอบต้องมี `pickupTime` เป็นเมื่อวานเท่านั้น

## คำสั่งเช็คผล

```js
const d = db['log-monitor-systems'].findOne({}, { sort: { _id: -1 } });
print('วันที่ : ' + d.createDate);
const b = d.orderPickUp;
print('Flash Premium : ' + b.pickupTimeFlashPremium        + '   (ต้องได้ 3)');
print('SPX Premium   : ' + b.pickupTimeSPXPremium          + '   (ต้องได้ 2)');
print('ปณ Premium    : ' + b.pickupTimeThailandPostPremium + '   (ต้องได้ 2)');
print('Flash ปกติ     : ' + b.pickupTimeFlash              + '   (เดิมกี่ใบ + 2)');
```

## ผลที่ต้องได้

| ช่อง | ค่าที่ถูก | ถ้าไม่ตรงแปลว่า |
|---|---:|---|
| `pickupTimeFlashPremium` | 3 | นับ Flash Premium ผิด |
| `pickupTimeSPXPremium` | 2 | นับ SPX Premium ผิด |
| `pickupTimeThailandPostPremium` | 2 | นับ ปณ Premium ผิด |
| **`pickupTimeFlash`** | **เดิม + 2** | **ถ้าเพิ่ม 5 = นับซ้ำ → บั๊ก** |

`pickupTimeFlash` ให้จดเลขเดิมไว้ก่อนกดปุ่ม แล้วเทียบว่าเพิ่มขึ้นแค่ 2 ใบเท่านั้น

> **ช่อง `orderDealer` / `orderChannel` เป็น 0 ไม่ใช่บั๊ก**
> เพราะร้านทดสอบไม่ได้เป็นร้าน dealer หรือ channel
> ถ้าอยากเทสส่วนนั้นต้องใช้ร้านประเภทนั้นโดยเฉพาะ

---

# ปิดงาน — ล้างข้อมูลทดสอบ

ต้องทำทุกครั้ง ไม่งั้นตัวเลขบน dev จะค้างเลขปลอมไว้ คนอื่นมาดูจะสับสน

```js
db.orders.deleteMany({ reference: /^ODP747-TEST-/ });
```

ลบเสร็จแล้ว **กดปุ่มทั้ง 2 อีกรอบ** เพื่อให้ตัวเลขกลับไปเป็นข้อมูลจริง

---

# เจอปัญหา

| อาการ | สาเหตุ / วิธีแก้ |
|---|---|
| ไม่เห็นกล่องเหลือง | environment ไม่ได้เปิดไว้ แจ้ง dev ตรวจ config |
| ขึ้นแดง Network Error | ยิงไปหา batch ไม่ถึง แจ้ง dev |
| ขึ้นแดง invalid batch key | key ฝั่งเว็บกับฝั่ง batch ไม่ตรงกัน แจ้ง dev |
| ขึ้นแดง "ใช้ได้เฉพาะ env dev" | กดผิด environment — ปุ่มนี้ใช้บน production ไม่ได้ |
| ปุ่มหมุนนาน | ปกติ สถิติพัสดุใช้ ~2 นาที ให้รอ |
| ตัวเลขเป็น 0 หมด | วันที่ของออเดอร์ไม่ตรง เช็ค `pickupTime` / `generateBillTime` ว่าเป็นเมื่อวานจริง |
| "ยังไม่มีข้อมูล" | batch ยังไม่จบ รอให้ขึ้นเขียวก่อนแล้วค่อยเช็ค |

---

## สรุปสิ่งที่ต้องผ่าน

ทั้ง 2 ข้อ: Flash Premium = 3, SPX Premium = 2, ปณ Premium = 2
และ **ยอดขนส่งปกติต้องไม่โดนบวกทับ**

ปุ่มนี้มีเฉพาะ env dev · กดได้เฉพาะช่วงทดสอบ · ข้อมูลที่กระทบเป็นข้อมูลบน dev เท่านั้น
