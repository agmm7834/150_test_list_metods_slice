# Python List metodlari va Slice bo'yicha test savollari

## 1-VARIANT

**1.** Quyidagi kod natijasida `a` ro'yxati qanday ko'rinishga keladi?
```python
a = [1, 2, 3]
a.append(4)
```
A) [1, 2, 3]  
B) [1, 2, 3, 4]  
C) [4, 1, 2, 3]  
D) [1, 2, 4, 3]

**2.** `insert()` metodining vazifasi nima?
A) Ro'yxat oxiriga element qo'shadi  
B) Ro'yxatning berilgan indeksiga element qo'shadi  
C) Ro'yxatdan element o'chiradi  
D) Ro'yxatni tozalaydi

**3.** Quyidagi kod natijasida `b` ning qiymati nima bo'ladi?
```python
a = [5, 10, 15]
b = a.pop()
```
A) [5, 10]  
B) 15  
C) [5, 10, 15]  
D) 5

**4.** `extend()` va `append()` metodlari orasidagi farq nima?
A) Farqi yo'q  
B) `extend()` ro'yxat qo'shadi, `append()` element qo'shadi  
C) `extend()` ro'yxat elementlarini qo'shadi, `append()` butun ro'yxatni bitta element sifatida qo'shadi  
D) `extend()` tezroq ishlaydi

**5.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3, 2, 4]
a.remove(2)
print(a)
```
A) [1, 3, 2, 4]  
B) [1, 3, 4]  
C) [1, 2, 3, 4]  
D) [3, 2, 4]

**6.** Slice yordamida ro'yxatning birinchi uchta elementini olish uchun qaysi kod ishlatiladi?
```python
a = [10, 20, 30, 40, 50]
```
A) `a[0:3]`  
B) `a[1:3]`  
C) `a[:4]`  
D) `a[0:2]`

**7.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3, 4, 5]
print(a[1:4])
```
A) [1, 2, 3]  
B) [2, 3, 4]  
C) [2, 3, 4, 5]  
D) [1, 2, 3, 4]

**8.** `clear()` metodi nima qiladi?
A) Ro'yxatning birinchi elementini o'chiradi  
B) Ro'yxatning barcha elementlarini o'chiradi  
C) Ro'yxatni reverse qiladi  
D) Ro'yxatni sort qiladi

**9.** Quyidagi kod natijasi nima?
```python
a = [3, 1, 4, 1, 5]
print(a.count(1))
```
A) 1  
B) 2  
C) 3  
D) 0

**10.** Ro'yxatni teskari tartibda olish uchun qaysi slice ishlatiladi?
```python
a = [1, 2, 3, 4, 5]
```
A) `a[-1:0]`  
B) `a[::-1]`  
C) `a[5:0]`  
D) `a.reverse()`

**11.** Quyidagi kod natijasida `a` nima bo'ladi?
```python
a = [10, 20, 30]
a.insert(1, 15)
```
A) [10, 15, 20, 30]  
B) [15, 10, 20, 30]  
C) [10, 20, 15, 30]  
D) [10, 20, 30, 15]

**12.** `index()` metodi nima qaytaradi?
A) Element qiymatini  
B) Elementning birinchi uchragan indeksini  
C) Elementning oxirgi uchragan indeksini  
D) Element sonini

**13.** Quyidagi kod xato beradimi?
```python
a = [1, 2, 3]
a.remove(5)
```
A) Yo'q, ro'yxat o'zgarmaydi  
B) Ha, ValueError beradi  
C) Yo'q, 0 qaytaradi  
D) Ha, IndexError beradi

**14.** Slice yordamida har ikkinchi elementni olish:
```python
a = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
```
A) `a[::2]`  
B) `a[2::]`  
C) `a[0:2]`  
D) `a[1:2]`

**15.** Quyidagi kod natijasi nima?
```python
a = [5, 2, 8, 1, 9]
a.sort()
print(a)
```
A) [9, 8, 5, 2, 1]  
B) [1, 2, 5, 8, 9]  
C) [5, 2, 8, 1, 9]  
D) [2, 1, 5, 8, 9]

**16.** Manfiy indeks bilan slice:
```python
a = [10, 20, 30, 40, 50]
print(a[-3:-1])
```
A) [30, 40]  
B) [20, 30]  
C) [30, 40, 50]  
D) [40, 50]

**17.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3]
b = [4, 5]
a.extend(b)
print(a)
```
A) [1, 2, 3, [4, 5]]  
B) [1, 2, 3, 4, 5]  
C) [[1, 2, 3], [4, 5]]  
D) [4, 5, 1, 2, 3]

**18.** `pop()` metodiga indeks bermasak nima bo'ladi?
A) Birinchi element o'chiriladi  
B) Oxirgi element o'chiriladi  
C) Xato beradi  
D) Hech narsa o'chirilmaydi

**19.** Quyidagi kod natijasi nima?
```python
a = [7, 3, 9, 1, 5]
a.sort(reverse=True)
print(a)
```
A) [1, 3, 5, 7, 9]  
B) [9, 7, 5, 3, 1]  
C) [7, 3, 9, 1, 5]  
D) [5, 1, 9, 3, 7]

**20.** Bo'sh ro'yxat yaratish:
A) `a = []`  
B) `a = list()`  
C) A va B to'g'ri  
D) `a = {}`

**21.** Slice orqali ro'yxatni o'zgartirish:
```python
a = [1, 2, 3, 4, 5]
a[1:3] = [20, 30]
print(a)
```
A) [1, 20, 30, 4, 5]  
B) [20, 30, 3, 4, 5]  
C) [1, 2, 20, 30, 5]  
D) [1, 20, 30]

**22.** Quyidagi kod natijasi nima?
```python
a = [10, 20, 30]
b = a.copy()
b.append(40)
print(len(a))
```
A) 3  
B) 4  
C) 0  
D) 1

**23.** `reverse()` metodi nima qaytaradi?
A) Teskari ro'yxatni  
B) None (ro'yxatni o'zida o'zgartiradi)  
C) Yangi ro'yxat  
D) True/False

**24.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3, 4, 5]
print(a[::3])
```
A) [1, 4]  
B) [1, 3, 5]  
C) [1, 2, 3]  
D) [3, 6, 9]

**25.** Ro'yxatdan oxirgi 3 elementni olish:
```python
a = [10, 20, 30, 40, 50, 60]
```
A) `a[-3:]`  
B) `a[3:]`  
C) `a[:3]`  
D) `a[-3:0]`

---

## 2-VARIANT

**1.** Quyidagi kod natijasi nima?
```python
a = []
a.append(1)
a.append(2)
print(a)
```
A) [1]  
B) [2]  
C) [1, 2]  
D) []

**2.** `insert(0, x)` nima qiladi?
A) Ro'yxat oxiriga x qo'shadi  
B) Ro'yxat boshiga x qo'shadi  
C) Birinchi elementni x bilan almashtiradi  
D) Xato beradi

**3.** Quyidagi kod natijasi nima?
```python
a = [5, 10, 15, 20]
a.pop(1)
print(a)
```
A) [5, 15, 20]  
B) [10, 15, 20]  
C) [5, 10, 20]  
D) [5, 10, 15]

**4.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3]
a.extend([4])
print(a)
```
A) [1, 2, 3, [4]]  
B) [1, 2, 3, 4]  
C) [4, 1, 2, 3]  
D) [[1, 2, 3], 4]

**5.** Bir xil qiymatga ega bo'lgan barcha elementlarni o'chirish uchun:
```python
a = [1, 2, 3, 2, 4, 2]
# 2 ni barcha joydan o'chirish kerak
```
A) `a.remove(2)` ni bir marta chaqirish kifoya  
B) `a.remove(2)` ni takroriy chaqirish kerak  
C) `a.clear()` ishlatish kerak  
D) Bu mumkin emas

**6.** Slice yordamida 2-indeksdan boshlab oxirigacha:
```python
a = [10, 20, 30, 40, 50]
```
A) `a[2:]`  
B) `a[2:5]`  
C) `a[:2]`  
D) `a[2:0]`

**7.** Quyidagi kod natijasi nima?
```python
a = [0, 1, 2, 3, 4, 5]
print(a[1::2])
```
A) [1, 2, 3]  
B) [1, 3, 5]  
C) [0, 2, 4]  
D) [2, 4]

**8.** Quyidagi kod natijasi nima?
```python
a = [10, 20, 30]
a.clear()
print(len(a))
```
A) 3  
B) 0  
C) None  
D) Xato

**9.** Ro'yxatda element bor yoki yo'qligini tekshirish:
A) `a.index(x)`  
B) `a.count(x) > 0`  
C) `x in a`  
D) B va C to'g'ri

**10.** Quyidagi kod natijasi nima?
```python
a = [5, 4, 3, 2, 1]
print(a[::-2])
```
A) [1, 3, 5]  
B) [5, 3, 1]  
C) [1, 2, 3, 4, 5]  
D) [5, 4, 3]

**11.** Quyidagi kod natijasi nima?
```python
a = [100]
a.insert(0, 50)
a.insert(0, 25)
print(a)
```
A) [25, 50, 100]  
B) [100, 50, 25]  
C) [50, 25, 100]  
D) [100, 25, 50]

**12.** Quyidagi kod xato beradimi?
```python
a = [1, 2, 3]
print(a.index(5))
```
A) Yo'q, -1 qaytaradi  
B) Ha, ValueError beradi  
C) Yo'q, None qaytaradi  
D) Ha, IndexError beradi

**13.** `remove()` metodi qaysi elementni o'chiradi?
A) Oxirgi topilgan elementni  
B) Birinchi topilgan elementni  
C) Barcha mos elementlarni  
D) Eng katta elementni

**14.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
print(a[::3])
```
A) [1, 4, 7, 10]  
B) [3, 6, 9]  
C) [1, 3, 5, 7, 9]  
D) [2, 5, 8]

**15.** Quyidagi kod natijasi nima?
```python
a = ['b', 'a', 'd', 'c']
a.sort()
print(a)
```
A) ['a', 'b', 'c', 'd']  
B) ['d', 'c', 'b', 'a']  
C) ['b', 'a', 'd', 'c']  
D) Xato

**16.** Quyidagi kod natijasi nima?
```python
a = [10, 20, 30, 40, 50]
print(a[-4:-2])
```
A) [20, 30]  
B) [10, 20]  
C) [30, 40]  
D) [20, 30, 40]

**17.** Quyidagi kod natijasi nima?
```python
a = [1]
a.append([2, 3])
print(len(a))
```
A) 1  
B) 2  
C) 3  
D) 0

**18.** Bo'sh ro'yxatda `pop()` chaqirilsa:
A) None qaytaradi  
B) 0 qaytaradi  
C) IndexError beradi  
D) Ro'yxat o'zgarmaydi

**19.** Quyidagi kod natijasi nima?
```python
a = [3, 1, 4, 1, 5, 9, 2]
a.reverse()
print(a)
```
A) [1, 1, 2, 3, 4, 5, 9]  
B) [2, 9, 5, 1, 4, 1, 3]  
C) [9, 5, 4, 3, 2, 1, 1]  
D) [3, 1, 4, 1, 5, 9, 2]

**20.** Slice bilan ro'yxat nusxasini yaratish:
```python
a = [1, 2, 3]
```
A) `b = a[:]`  
B) `b = a.copy()`  
C) A va B to'g'ri  
D) `b = a`

**21.** Quyidagi kod natijasi nima?
```python
a = [10, 20, 30, 40, 50]
a[1:4] = []
print(a)
```
A) [10, 50]  
B) [10, 20, 30, 40, 50]  
C) [20, 30, 40]  
D) []

**22.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3]
b = a
a.append(4)
print(len(b))
```
A) 3  
B) 4  
C) 0  
D) Xato

**23.** `sort()` metodi nima qaytaradi?
A) Tartiblangan ro'yxat  
B) None  
C) True  
D) Yangi ro'yxat

**24.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3, 4, 5, 6]
print(a[1:5:2])
```
A) [2, 4]  
B) [1, 3, 5]  
C) [2, 3, 4]  
D) [2, 4, 6]

**25.** Ro'yxatdan o'rtadagi elementlarni o'chirish:
```python
a = [1, 2, 3, 4, 5]
# 2, 3, 4 ni o'chirish
```
A) `a[1:4] = []`  
B) `a.remove(2,3,4)`  
C) `a.clear()`  
D) `a[1:3] = []`

---

## 3-VARIANT

**1.** Quyidagi kod natijasi nima?
```python
a = [10, 20]
a.append(30)
a.append(40)
print(a)
```
A) [10, 20, 30]  
B) [10, 20, 30, 40]  
C) [30, 40]  
D) [40]

**2.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3, 4, 5]
a.insert(2, 99)
print(a)
```
A) [1, 2, 99, 3, 4, 5]  
B) [1, 99, 2, 3, 4, 5]  
C) [1, 2, 3, 99, 4, 5]  
D) [99, 1, 2, 3, 4, 5]

**3.** Quyidagi kod natijasida qaytgan qiymat nima?
```python
a = [100, 200, 300]
x = a.pop(0)
```
A) [200, 300]  
B) 100  
C) 0  
D) 300

**4.** Quyidagi kod natijasi nima?
```python
a = [1, 2]
b = [3, 4, 5]
a.extend(b)
print(len(a))
```
A) 2  
B) 5  
C) 3  
D) 7

**5.** Quyidagi kod nechta element o'chiradi?
```python
a = [5, 10, 5, 20, 5, 30]
a.remove(5)
```
A) 0  
B) 1  
C) 3  
D) Hammasi

**6.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3, 4, 5]
print(a[:3])
```
A) [1, 2, 3]  
B) [1, 2]  
C) [2, 3, 4]  
D) [1, 2, 3, 4]

**7.** Quyidagi kod natijasi nima?
```python
a = list(range(10))
print(a[2:8:2])
```
A) [2, 4, 6]  
B) [2, 4, 6, 8]  
C) [0, 2, 4, 6, 8]  
D) [2, 3, 4, 5, 6, 7]

**8.** Quyidagi koddan so'ng `a` da nechta element qoladi?
```python
a = [1, 2, 3, 4, 5]
a.clear()
```
A) 5  
B) 0  
C) 1  
D) None

**9.** Quyidagi kod natijasi nima?
```python
a = [7, 8, 9, 8, 7]
print(a.count(8))
```
A) 1  
B) 2  
C) 3  
D) 5

**10.** Quyidagi kod natijasi nima?
```python
a = [10, 20, 30, 40, 50]
print(a[::-1])
```
A) [50, 40, 30, 20, 10]  
B) [10, 20, 30, 40, 50]  
C) [40, 30, 20, 10]  
D) Xato

**11.** Quyidagi kod natijasi nima?
```python
a = [5, 10, 15]
a.insert(10, 20)
print(a)
```
A) [5, 10, 15, 20]  
B) Xato  
C) [5, 10, 15]  
D) [20, 5, 10, 15]

**12.** Quyidagi kod natijasi nima?
```python
a = [3, 1, 4, 1, 5]
print(a.index(1))
```
A) 1  
B) 2  
C) 3  
D) [1, 3]

**13.** Quyidagi kod xato beradimi?
```python
a = []
a.remove(1)
```
A) Yo'q  
B) Ha, ValueError  
C) Ha, IndexError  
D) Ha, TypeError

**14.** Quyidagi kod natijasi nima?
```python
a = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
print(a[1:8:3])
```
A) [1, 4, 7]  
B) [1, 4, 7, 10]  
C) [0, 3, 6]  
D) [1, 2, 3]

**15.** Quyidagi kod natijasi nima?
```python
a = [9, 3, 7, 1, 5]
a.sort()
print(a[0])
```
A) 9  
B) 1  
C) 3  
D) 5

**16.** Quyidagi kod natijasi nima?
```python
a = [10, 20, 30, 40, 50]
print(a[-2:])
```
A) [40, 50]  
B) [50]  
C) [30, 40, 50]  
D) [40]

**17.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3]
a.extend([[4, 5]])
print(len(a))
```
A) 3  
B) 4  
C) 5  
D) 2

**18.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3, 4, 5]
x = a.pop()
y = a.pop()
print(x + y)
```
A) 9  
B) 7  
C) 5  
D) 3

**19.** Quyidagi kod natijasi nima?
```python
a = [10, 5, 20, 15]
a.sort(reverse=True)
print(a[1])
```
A) 20  
B) 15  
C) 10  
D) 5

**20.** Quyidagi kod to'g'ri ro'yxat nusxasini yaratadimi?
```python
a = [1, 2, 3]
b = a
```
A) Ha  
B) Yo'q, ular bir xil ro'yxatga ishora qiladi  
C) Ha, lekin faqat o'qish uchun  
D) Xato beradi

**21.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3, 4, 5, 6]
a[2:5] = [30, 40]
print(a)
```
A) [1, 2, 30, 40, 6]  
B) [1, 2, 30, 40, 5, 6]  
C) [1, 2, 3, 30, 40]  
D) [30, 40, 4, 5, 6]

**22.** Quyidagi kod natijasi nima?
```python
a = [10, 20, 30]
b = a.copy()
a.clear()
print(len(b))
```
A) 0  
B) 3  
C) None  
D) Xato

**23.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3]
a.reverse()
a.reverse()
print(a)
```
A) [3, 2, 1]  
B) [1, 2, 3]  
C) []  
D) [2, 1, 3]

**24.** Quyidagi kod natijasi nima?
```python
a = [5, 10, 15, 20, 25, 30]
print(a[1:6:2])
```
A) [10, 20, 30]  
B) [10, 20]  
C) [5, 15, 25]  
D) [10, 15, 20]

**25.** Manfiy qadam bilan slice:
```python
a = [1, 2, 3, 4, 5]
print(a[4:1:-1])
```
A) [5, 4, 3, 2]  
B) [5, 4, 3]  
C) [4, 3, 2]  
D) [5, 4, 3, 2, 1]

---

## 4-VARIANT

**1.** Quyidagi kod natijasi nima?
```python
a = []
a.append([1, 2, 3])
print(len(a))
```
A) 0  
B) 1  
C) 3  
D) 4

**2.** Quyidagi kod natijasi nima?
```python
a = [10, 20, 30]
a.insert(-1, 25)
print(a)
```
A) [25, 10, 20, 30]  
B) [10, 20, 30, 25]  
C) [10, 20, 25, 30]  
D) [10, 25, 20, 30]

**3.** Quyidagi kod natijasi nima?
```python
a = [5, 10, 15]
a.pop(1)
a.pop(0)
print(a)
```
A) [15]  
B) [5]  
C) [10]  
D) []

**4.** Quyidagi kod natijasi nima?
```python
a = [1]
a.extend([2, 3, 4])
a.extend([5])
print(len(a))
```
A) 3  
B) 5  
C) 4  
D) 2

**5.** Quyidagi kod nima qiladi?
```python
a = [10, 20, 30, 20]
while 20 in a:
    a.remove(20)
```
A) Birinchi 20 ni o'chiradi  
B) Barcha 20 larni o'chiradi  
C) Xato beradi  
D) Hech narsa qilmaydi

**6.** Quyidagi kod natijasi nima?
```python
a = [10, 20, 30, 40, 50]
print(a[2:])
```
A) [30, 40, 50]  
B) [20, 30, 40, 50]  
C) [30, 40]  
D) [10, 20, 30]

**7.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3, 4, 5, 6, 7, 8]
print(a[::4])
```
A) [1, 5]  
B) [4, 8]  
C) [1, 5, 9]  
D) [1, 4, 7]

**8.** Quyidagi ikki kod bir xil natija beradimi?
```python
# Kod 1
a = [1, 2, 3]
a.clear()

# Kod 2
a = [1, 2, 3]
a = []
```
A) Ha, ikkalasi ham bir xil  
B) Yo'q, farq bor  
C) Faqat birinchisi ishlaydi  
D) Faqat ikkinchisi ishlaydi

**9.** Quyidagi kod natijasi nima?
```python
a = "python"
b = list(a)
print(b.count('p'))
```
A) 0  
B) 1  
C) 2  
D) Xato

**10.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3, 4, 5]
print(a[-1:-4:-1])
```
A) [5, 4, 3]  
B) [5, 4, 3, 2]  
C) [4, 3, 2]  
D) [5, 4]

**11.** Quyidagi kod natijasi nima?
```python
a = list(range(5))
a.insert(100, 99)
print(a)
```
A) Xato  
B) [0, 1, 2, 3, 4, 99]  
C) [99, 0, 1, 2, 3, 4]  
D) [0, 1, 2, 3, 4]

**12.** Quyidagi kod natijasi nima?
```python
a = [5, 3, 8, 3, 9]
print(a.index(3))
```
A) 3  
B) 1  
C) [1, 3]  
D) 2

**13.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3]
b = a
b.remove(2)
print(a)
```
A) [1, 2, 3]  
B) [1, 3]  
C) [2]  
D) [1, 2]

**14.** Quyidagi kod natijasi nima?
```python
a = [10, 20, 30, 40, 50, 60, 70]
print(a[1:6:2])
```
A) [20, 40, 60]  
B) [10, 30, 50]  
C) [20, 30, 40]  
D) [20, 40]

**15.** Quyidagi kod natijasi nima?
```python
a = [5, 2, 8, 1, 9]
b = a.sort()
print(b)
```
A) [1, 2, 5, 8, 9]  
B) None  
C) [5, 2, 8, 1, 9]  
D) Xato

**16.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
print(a[:-5])
```
A) [1, 2, 3, 4, 5]  
B) [6, 7, 8, 9, 10]  
C) [1, 2, 3, 4]  
D) [1, 2, 3, 4, 5, 6]

**17.** Quyidagi kod natijasi nima?
```python
a = [1, 2]
b = [3, 4]
a.append(b)
print(len(a))
```
A) 2  
B) 3  
C) 4  
D) 5

**18.** Quyidagi kod natijasi nima?
```python
a = [10, 20, 30]
a.pop()
a.pop()
a.pop()
print(len(a))
```
A) 0  
B) 3  
C) 1  
D) Xato

**19.** Quyidagi kod natijasi nima?
```python
a = [5, 1, 9, 3, 7]
a.reverse()
print(a[2])
```
A) 9  
B) 7  
C) 3  
D) 1

**20.** Quyidagi kod to'g'ri nusxa yaratadimi?
```python
a = [1, 2, 3]
b = a[:]
a.append(4)
print(3 in b)
```
A) False  
B) True  
C) Xato  
D) None

**21.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3, 4, 5]
a[1:4] = [10]
print(a)
```
A) [1, 10, 5]  
B) [1, 10, 2, 3, 4, 5]  
C) [1, 2, 10, 4, 5]  
D) [1, 10, 4, 5]

**22.** Quyidagi kod natijasi nima?
```python
a = [10]
b = a.copy()
a = a + [20]
print(b)
```
A) [10]  
B) [10, 20]  
C) [20]  
D) []

**23.** Quyidagi kod natijasi nima?
```python
a = [3, 1, 2]
a.sort()
a.append(4)
a.reverse()
print(a)
```
A) [4, 3, 2, 1]  
B) [1, 2, 3, 4]  
C) [4, 1, 2, 3]  
D) [3, 2, 1, 4]

**24.** Quyidagi kod natijasi nima?
```python
a = [0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
print(a[9:2:-2])
```
A) [9, 7, 5, 3]  
B) [9, 7, 5]  
C) [8, 6, 4]  
D) [9, 7, 5, 3, 1]

**25.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3, 4, 5]
b = a[1:-1]
print(b)
```
A) [2, 3, 4]  
B) [1, 2, 3, 4]  
C) [2, 3, 4, 5]  
D) [2, 3]

---

## 5-VARIANT

**1.** Quyidagi kod natijasi nima?
```python
a = [5]
a.append(10)
a.append(15)
a.append(20)
print(sum(a))
```
A) 50  
B) 20  
C) 40  
D) 45

**2.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3, 4, 5]
a.insert(5, 6)
print(a)
```
A) [1, 2, 3, 4, 5, 6]  
B) Xato  
C) [1, 2, 3, 4, 6, 5]  
D) [6, 1, 2, 3, 4, 5]

**3.** Quyidagi kod natijasi nima?
```python
a = [10, 20, 30, 40]
x = a.pop(2)
print(x, len(a))
```
A) 30 3  
B) 20 3  
C) 30 4  
D) 40 3

**4.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3]
b = [4, 5]
c = [6]
a.extend(b)
a.extend(c)
print(a)
```
A) [1, 2, 3, 4, 5, 6]  
B) [[1, 2, 3], [4, 5], [6]]  
C) [1, 2, 3, [4, 5], 6]  
D) Xato

**5.** Quyidagi kod natijasi nima?
```python
a = [7, 3, 7, 1, 7]
a.remove(7)
print(a.count(7))
```
A) 0  
B) 1  
C) 2  
D) 3

**6.** Quyidagi kod natijasi nima?
```python
a = [10, 20, 30, 40, 50]
print(a[:4])
```
A) [10, 20, 30, 40]  
B) [10, 20, 30]  
C) [20, 30, 40, 50]  
D) [10, 20, 30, 40, 50]

**7.** Quyidagi kod natijasi nima?
```python
a = list(range(20))
print(a[5:15:3])
```
A) [5, 8, 11, 14]  
B) [5, 8, 11]  
C) [3, 6, 9, 12, 15]  
D) [5, 10, 15]

**8.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3, 4, 5]
b = a
a.clear()
print(b)
```
A) [1, 2, 3, 4, 5]  
B) []  
C) None  
D) Xato

**9.** Quyidagi kod natijasi nima?
```python
a = [10, 20, 30, 20, 10]
print(a.count(10) + a.count(20))
```
A) 2  
B) 4  
C) 5  
D) 3

**10.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3, 4, 5, 6, 7, 8, 9]
print(a[8:0:-2])
```
A) [9, 7, 5, 3, 1]  
B) [9, 7, 5, 3]  
C) [8, 6, 4, 2]  
D) [9, 7, 5]

**11.** Quyidagi kod natijasi nima?
```python
a = [100, 200, 300]
a.insert(-2, 150)
print(a)
```
A) [100, 150, 200, 300]  
B) [100, 200, 150, 300]  
C) [150, 100, 200, 300]  
D) [100, 200, 300, 150]

**12.** Quyidagi kod nima qaytaradi?
```python
a = [2, 4, 6, 8, 10, 6]
print(a.index(6))
```
A) 2  
B) 5  
C) [2, 5]  
D) 6

**13.** Quyidagi kod natijasi nima?
```python
a = [10, 20, 30]
a.remove(20)
a.insert(1, 25)
print(a)
```
A) [10, 25, 30]  
B) [10, 20, 25, 30]  
C) [25, 10, 30]  
D) [10, 30, 25]

**14.** Quyidagi kod natijasi nima?
```python
a = "hello"
b = list(a)
print(b[::2])
```
A) ['h', 'l', 'o']  
B) ['e', 'l']  
C) ['h', 'e', 'l', 'l', 'o']  
D) ['h', 'l']

**15.** Quyidagi kod natijasi nima?
```python
a = [9, 3, 6, 1, 4]
a.sort()
print(a[-1])
```
A) 1  
B) 9  
C) 4  
D) 6

**16.** Quyidagi kod natijasi nima?
```python
a = [10, 20, 30, 40, 50, 60]
print(a[-5:-2])
```
A) [20, 30, 40]  
B) [10, 20, 30]  
C) [30, 40, 50]  
D) [20, 30]

**17.** Quyidagi kod natijasi nima?
```python
a = [1]
a.append(2)
a.extend([3])
a.insert(0, 0)
print(a)
```
A) [0, 1, 2, 3]  
B) [1, 2, 3, 0]  
C) [0, 1, 2, [3]]  
D) [0, 2, 3, 1]

**18.** Quyidagi kod natijasi nima?
```python
a = [5, 10, 15, 20, 25]
a.pop()
a.pop(0)
print(a)
```
A) [10, 15, 20]  
B) [5, 10, 15]  
C) [15, 20, 25]  
D) [10, 15]

**19.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3, 4, 5]
a.reverse()
a.sort()
print(a)
```
A) [5, 4, 3, 2, 1]  
B) [1, 2, 3, 4, 5]  
C) [2, 3, 4, 5, 1]  
D) [1, 5, 4, 3, 2]

**20.** Quyidagi kod natijasi nima?
```python
a = [10, 20, 30]
b = a.copy()
b[0] = 100
print(a[0])
```
A) 100  
B) 10  
C) 20  
D) 30

**21.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3, 4, 5, 6, 7]
a[2:5] = [30, 40, 50, 60]
print(len(a))
```
A) 7  
B) 8  
C) 6  
D) 9

**22.** Quyidagi kod natijasi nima?
```python
a = [5, 10]
b = a
a = a + [15]
print(b)
```
A) [5, 10]  
B) [5, 10, 15]  
C) [15]  
D) [10, 15]

**23.** Quyidagi kod natijasi nima?
```python
a = []
a.append(1)
a.reverse()
a.append(2)
print(a)
```
A) [2, 1]  
B) [1, 2]  
C) [2]  
D) [1]

**24.** Quyidagi kod natijasi nima?
```python
a = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
print(a[2:9:3])
```
A) [3, 6, 9]  
B) [2, 5, 8]  
C) [3, 6]  
D) [2, 5, 8, 11]

**25.** Quyidagi kod natijasi nima?
```python
a = [5, 10, 15, 20, 25]
b = a[:]
a[0] = 50
print(b[0])
```
A) 50  
B) 5  
C) 10  
D) 0
