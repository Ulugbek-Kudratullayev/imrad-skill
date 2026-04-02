# IMRAD ilmiy maqola generatori

Foydalanuvchi mavzu beradi, sen IMRAD tuzilmasiga mos to'liq ilmiy maqolani `.md` va `.docx` formatda yaratib berishng kerak.

Kiritilgan ma'lumotlar: $ARGUMENTS

---

## 1-qadam: Ma'lumotlarni aniqlash

Foydalanuvchidan quyidagilarni so'ra (agar $ARGUMENTS ichida berilmagan bo'lsa):

1. **Mavzu** — maqola mavzusi (MAJBURIY)
2. **Muallif** — to'liq ism-sharif (ixtiyoriy, berilmasa `[Muallif kiritiladi]`)
3. **Tashkilot nomi va lavozimi** (ixtiyoriy, berilmasa `[Tashkilot nomi va lavozimi kiritiladi]`)
4. **Email** (ixtiyoriy, berilmasa `[Email kiritiladi]`)

Agar foydalanuvchi faqat mavzu bergan bo'lsa — hech narsa so'ramasdan, qolgan maydonlarga `[...kiritiladi]` yozib, to'g'ridan-to'g'ri maqolani yozishga o'tish kerak.

---

## 2-qadam: IMRAD maqolani yozish

Quyidagi IMRAD tuzilmasiga **qat'iy** amal qilib maqola yoz:

### Maqola tuzilishi (tartib bilan):

1. **MAVZU** — katta harflarda, markazda
2. **Muallif**
3. **Tashkilot nomi va lavozimi**
4. **Email**
5. **Annotatsiya** — o'zbek tilida, 150–200 so'z. Maqolaning maqsadi, dolzarbligi, asosiy mazmuni va qisqa xulosasi aks etsin.
6. **Annotation** — annotatsiyaning akademik ingliz tilidagi varianti. Sodda tarjima emas, ilmiy uslubdagi inglizcha matn bo'lsin.
7. **Kalit so'zlar** — o'zbek tilida, 8–12 ta
8. **Key words** — ingliz tilida, 8–12 ta
9. **KIRISH (INTRODUCTION)**
10. **ADABIYOTLAR TAHLILI VA USULLAR (LITERATURE REVIEW AND METHODS)**
11. **MUHOKAMA (DISCUSSION)**
12. **NATIJALAR (RESULTS)**
13. **XULOSA (CONCLUSION)**
14. **ADABIYOTLAR RO'YXATI (REFERENCES)**

---

### Bo'limlar bo'yicha ko'rsatmalar:

#### KIRISH (INTRODUCTION)
- Mavzuning dolzarbligini ochib ber.
- Muammoning zamonaviy ahamiyatini ko'rsat.
- Tadqiqot maqsadini aniq ifodala.
- Zarur bo'lsa, tadqiqot savoli yoki gipotezani kirit.
- Kirish umumiy emas, mavzuga yo'naltirilgan bo'lsin.

#### ADABIYOTLAR TAHLILI VA USULLAR (LITERATURE REVIEW AND METHODS)
- Mavzu bo'yicha ilmiy qarashlar, mavjud yondashuvlar va nazariy asoslarni tahlil qil.
- Asosiy tushunchalar, oldingi tadqiqotlar va yondashuvlarni qisqacha ko'rsat.
- Tadqiqotda qo'llangan usullarni bayon qil (tahlil, taqqoslash, umumlashtirish, sistemali yondashuv, kuzatish).
- Zarur joylarda [1], [2], [3] ko'rinishida iqtiboslardan foydalaning.

#### MUHOKAMA (DISCUSSION)
- Mavzuning asosiy jihatlarini chuqur muhokama qil.
- Afzalliklar, muammolar, cheklovlar va amaliy ahamiyatni och.
- Tahliliy yondashuv ustun bo'lsin.
- Faktlarni izohla va sharhla.
- Zarur joylarda ilmiy manbalarga ishora qil.

#### NATIJALAR (RESULTS)
- Asosiy natijalarni aniq va tizimli shaklda bayon qil.
- Natijalar mavzuga mos ravishda konkret ko'rsatilsin.
- Nazariy maqola bo'lsa, erishilgan ilmiy xulosalar va tahliliy natijalar berilsin.
- Amaliy ahamiyatga ega jihatlar ajratib ko'rsatilsin.

#### XULOSA (CONCLUSION)
- Maqoladagi asosiy fikrlar umumlashtirilsin.
- Yakuniy ilmiy xulosalar bayon qilinsin.
- Zarur bo'lsa, amaliy tavsiyalar ham berilsin.
- Xulosa yangi bo'lim emas, balki maqolaning mantiqiy yakuni bo'lsin.

#### ADABIYOTLAR RO'YXATI (REFERENCES)
- Kamida 5 ta, tavsiya 8–11 ta manba keltirilsin.
- Format: `1. Muallif. Asar nomi // Manba nomi. – Yil. – Bet.`
- Muallif va asar nomi asl tilda berilsin.
- Matn ichidagi [1], [2] havolalar ro'yxat bilan mos bo'lsin.

---

## Matn yozish QOIDALARI (MAJBURIY)

### Uslub
- Matn ilmiy-uslubiy, rasmiy va professional bo'lsin.
- Matn mantiqan izchil, ravon va akademik tilda yozilsin.
- Sun'iy yoki juda umumiy gaplar emas, mazmunli va tahliliy fikrlar berilsin.
- Matn o'zbek tilida yozilsin.
- Plagiatga o'xshash, qolipli va takroriy iboralardan qoching.
- Akademik ohang saqlansin.

### Format
- **YAXLIT PARAGRAF uslubida yoz** — list, ro'yxat, bullet-point ISHLATMA.
- Maqola **10 bet atrofida** bo'lsin — juda qisqa yozma.
- Maqola to'liq ko'rinishda bo'lsin, bo'limlar orasida uzilish bo'lmasin.
- Har bir bo'lim mavzuga bevosita xizmat qilsin, mavzudan chetga chiqilmasin.

---

## 3-qadam: Fayllarni yaratish

### 3.1. Avval `.md` faylni yozish

Maqolani quyidagi formatda `.md` fayl sifatida joriy papkaga saqlash:

```
**MAVZU**
[MAVZU NOMI]

**Muallif:**
[muallif]

**Tashkilot nomi va lavozimi:**
[tashkilot/lavozim]

**Email:**
[email]

**Annotatsiya:**
[annotatsiya matni]

**Annotation:**
[annotation matni]

**Kalit so'zlar:**
[kalit so'zlar]

**Key words:**
[key words]

# KIRISH (INTRODUCTION)
[matn]

# ADABIYOTLAR TAHLILI VA USULLAR (LITERATURE REVIEW AND METHODS)
[matn]

# MUHOKAMA (DISCUSSION)
[matn]

# NATIJALAR (RESULTS)
[matn]

# XULOSA (CONCLUSION)
[matn]

# ADABIYOTLAR RO'YXATI (REFERENCES)
1. ...
2. ...
```

### 3.2. Keyin `.docx` faylni Python skript orqali yaratish

`python-docx` kutubxonasi orqali `.docx` fayl yaratish uchun Python skript yozib ishga tushir.

**DOCX formatlash standartlari:**

```python
from docx import Document
from docx.shared import Pt, Cm
from docx.enum.text import WD_ALIGN_PARAGRAPH
from docx.enum.table import WD_TABLE_ALIGNMENT

doc = Document()

# Sahifa sozlamalari
section = doc.sections[0]
section.page_width = Cm(21.0)
section.page_height = Cm(29.7)
section.left_margin = Cm(3.0)
section.right_margin = Cm(1.5)
section.top_margin = Cm(2.0)
section.bottom_margin = Cm(2.0)

# Normal style
style = doc.styles['Normal']
font = style.font
font.name = 'Times New Roman'
font.size = Pt(14)
style.paragraph_format.line_spacing = 1.5

def add_bold_center(text, size=14):
    """Markazlashtirilgan qalin sarlavha"""
    p = doc.add_paragraph()
    p.alignment = WD_ALIGN_PARAGRAPH.CENTER
    run = p.add_run(text)
    run.bold = True
    run.font.size = Pt(size)
    run.font.name = 'Times New Roman'
    return p

def add_label_value(label, value):
    """Label: value formatida qator"""
    p = doc.add_paragraph()
    p.alignment = WD_ALIGN_PARAGRAPH.LEFT
    run_label = p.add_run(label)
    run_label.bold = True
    run_label.font.size = Pt(14)
    run_label.font.name = 'Times New Roman'
    run_value = p.add_run(value)
    run_value.font.size = Pt(14)
    run_value.font.name = 'Times New Roman'
    return p

def add_normal(text, size=14, bold=False, italic=False, alignment=WD_ALIGN_PARAGRAPH.JUSTIFY):
    """Oddiy paragraf — birinchi qator chekinishi bilan"""
    p = doc.add_paragraph()
    p.alignment = alignment
    p.paragraph_format.first_line_indent = Cm(1.25)
    run = p.add_run(text)
    run.font.size = Pt(size)
    run.font.name = 'Times New Roman'
    run.bold = bold
    run.italic = italic
    return p
```

**DOCX yaratish qoidalari:**
- Shrift: Times New Roman, 14pt
- Qatorlar oralig'i: 1.5
- Sahifa: A4, chap 3cm, o'ng 1.5cm, yuqori/pastki 2cm
- Birinchi qator chekinishi: 1.25cm
- Sarlavhalar: qalin, markazda
- Asosiy matn: ikki tomonlama tekislash (Justify)
- Mavzu: 16pt, qalin, markazda
- Agar jadval kerak bo'lsa — `doc.add_table()` bilan yaratish, `Table Grid` stili
- Agar diagramma kerak bo'lsa — `matplotlib` bilan yaratib, hujjatga qo'shish

### 3.3. Skriptni ishga tushirish

Python skriptini yozib, Bash orqali ishga tushir. Yaratilgan skriptni keyin o'chirib tashla.

---

## Diagrammalar (kerak bo'lganda)

Agar maqola mavzusi diagramma talab etsa (qiyosiy tahlil, arxitektura, statistika va h.k.):

1. `matplotlib` orqali diagramma yaratish
2. `.png` fayl sifatida saqlash
3. `.docx` hujjatga qo'shish
4. Ostiga izoh yozish: `{raqam}-rasm. {izoh}` — 12pt, kursiv, markazda

---

## Fayl nomlash

- `.md` fayl: `[MAVZU NOMI].md` — joriy papkada
- `.docx` fayl: `[MAVZU NOMI].docx` — joriy papkada
- Skript fayli: yaratilgandan keyin o'chirilsin

---

## Yakuniy xabar

Ish tugagach, foydalanuvchiga quyidagilarni xabar qil:
- Yaratilgan fayllar ro'yxati va joylashuvi
- Maqola tuzilishi (qisqacha jadval: bo'lim nomlari)
- Adabiyotlar soni
