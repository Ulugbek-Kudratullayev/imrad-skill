# imrad-skill

IMRAD ilmiy maqola generatori — Claude Code skill.

## Tavsif

Bu skill Claude Code uchun yaratilgan bo'lib, foydalanuvchi mavzu berganda IMRAD (Introduction, Methods, Results, and Discussion) tuzilmasiga mos to'liq ilmiy maqolani `.md` va `.docx` formatda avtomatik yaratib beradi.

## Xususiyatlari

- O'zbek tilida ilmiy maqola yozadi
- IMRAD standartiga to'liq mos
- `.md` va `.docx` formatda chiqaradi
- Times New Roman 14pt, 1.5 interval, A4 format
- Annotatsiya o'zbek va ingliz tillarida
- Kamida 5-11 ta adabiyot manbalari
- Kerak bo'lganda `matplotlib` diagrammalari

## O'rnatish

Skill faylini Claude Code commands papkasiga nusxalang:

```bash
# macOS/Linux
cp maqola.md ~/.claude/commands/maqola.md

# Windows
copy maqola.md %USERPROFILE%\.claude\commands\maqola.md
```

## Foydalanish

Claude Code ichida:

```
/maqola Sun'iy intellekt ta'lim tizimida
```

Yoki faqat `/maqola` deb yozing va mavzuni keyin kiriting.

## Maqola tuzilishi

| # | Bo'lim |
|---|--------|
| 1 | Mavzu, Muallif, Tashkilot, Email |
| 2 | Annotatsiya (UZ + EN) |
| 3 | Kalit so'zlar (UZ + EN) |
| 4 | Kirish (Introduction) |
| 5 | Adabiyotlar tahlili va usullar (Literature Review and Methods) |
| 6 | Muhokama (Discussion) |
| 7 | Natijalar (Results) |
| 8 | Xulosa (Conclusion) |
| 9 | Adabiyotlar ro'yxati (References) |

## Litsenziya

MIT
