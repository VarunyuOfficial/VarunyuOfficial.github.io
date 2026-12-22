# Integrity Checking in Linux

## ขั้นตอนการทดลอง

### 1. สร้างไฟล์และเขียนข้อความลงในไฟล์

```bash
echo "Hello Warunyu" > Warunyu715.txt
```

### 2. แสดงเนื้อหาภายในไฟล์

```bash
cat Warunyu715.txt
```

**ผลลัพธ์**
```text
Hello Warunyu
```

### 3. ตรวจสอบค่า Hash ก่อนแก้ไขไฟล์

```bash
sha256sum Warunyu715.txt
```

**ผลลัพธ์**
```text
b8ed82bdf506cf9edb8fd827e0b9dc450d559d5400617254224be6a6a9a3b1fb  Warunyu715.txt
```

### 4. แก้ไขเนื้อหาภายในไฟล์

```bash
echo "Hello" > Warunyu715.txt
```

### 5. แสดงเนื้อหาหลังแก้ไขไฟล์

```bash
cat Warunyu715.txt
```

**ผลลัพธ์**
```text
Hello
```

### 6. ตรวจสอบค่า Hash หลังแก้ไขไฟล์

```bash
sha256sum Warunyu715.txt
```

**ผลลัพธ์**
```text
66a045b452102c59d840ec097d59d9467e13a3f34f6494e539ffd32c1bb35f18  Warunyu715.txt
```

![Integrity-Checking](./image/Integrity-Checking.png)
