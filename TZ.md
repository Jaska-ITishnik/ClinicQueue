# ClinicQueue — Texnik topshiriq (TZ)

> **Hujjat versiyasi:** 1.0 · **Sana:** 2026-12-09
> **Manba:** "Klinika navbat tizimi: mental model, imkoniyatlar va AI" taqdimoti
> **Loyiha nomi:** ClinicQueue · **Django paketi:** `clinicqueue`

---

## Mundarija

0. [Hujjatdan foydalanish](#0-hujjatdan-foydalanish)
1. [Loyiha haqida](#1-loyiha-haqida)
2. [Atamalar lug'ati](#2-atamalar-lugati)
3. [Ishtirokchilar va rollar](#3-ishtirokchilar-va-rollar)
4. [Arxitektura va texnologiyalar](#4-arxitektura-va-texnologiyalar)
5. [Ma'lumotlar modeli](#5-malumotlar-modeli)
6. [Asosiy biznes-qoidalar (tizim yadrosi)](#6-asosiy-biznes-qoidalar-tizim-yadrosi)
7. [Funksional talablar (modullar bo'yicha)](#7-funksional-talablar)
8. [REST API spetsifikatsiyasi](#8-rest-api-spetsifikatsiyasi)
9. [Telegram bot: suhbat oqimlari](#9-telegram-bot-suhbat-oqimlari)
10. [Fon vazifalari (Celery)](#10-fon-vazifalari-celery)
11. [AI qatlami](#11-ai-qatlami)
12. [Xavfsizlik va shaxsiy ma'lumotlar](#12-xavfsizlik-va-shaxsiy-malumotlar)
13. [Nofunksional talablar](#13-nofunksional-talablar)
14. [Testlash talablari](#14-testlash-talablari)
15. [Ishlab chiqish ketma-ketligi (sprintlar)](#15-ishlab-chiqish-ketma-ketligi-sprintlar)
16. [Pilot](#16-pilot)
17. [Keyingi bosqichlar (MVP'dan tashqari)](#17-keyingi-bosqichlar)
18. [Xavflar va ochiq savollar](#18-xavflar-va-ochiq-savollar)
19. [Ilovalar](#19-ilovalar)

---

## 0. Hujjatdan foydalanish

- Har bir talab noyob ID'ga ega: `FR-xxx` (funksional), `NFR-xxx` (nofunksional), `BR-xxx` (biznes-qoida), `T-xxx` (test).
- Har bir talab bosqich belgisi bilan:
  - **[MVP]** — 1–4 haftalik sprintlarda albatta quriladi;
  - **[V2]** — 2-versiya (MVP'dan keyin);
  - **[AI]** — AI qatlami (ma'lumot yig'ilgandan keyin).
- So'zlar ma'nosi: **SHART** — majburiy; **KERAK** — kuchli tavsiya; **MUMKIN** — ixtiyoriy.
- Qoida: **har bir funksiya to'rt ishtirokchidan (bemor, registrator, shifokor, klinika egasi) kamida bittasining og'rig'ini yechishi shart.** Hech kimnikini yechmasa — MVP'ga kirmaydi.

---

## 1. Loyiha haqida

### 1.1. Muammo

Bugun klinikaga navbat telefon, qog'oz va omadga bog'liq:

1. Bemor klinikaga qo'ng'iroq qiladi — liniya band.
2. Qayta qo'ng'iroq qiladi — "ertaga ertalab keling".
3. Registrator daftarga yozadi.
4. Bemor klinikada noma'lum vaqt kutadi.

Raqamlar:
- Qabullarning **5–39%** iga bemorlar kelmay qoladi (klinika turiga qarab) — PMC4447667.
- Oddiy telefon eslatmasi kelmay qolishni atigi **16.3% → 15.8%** ga kamaytirgan — PMC4714455.

Ikki tomonlama og'riq: bemor uzoq kutadi; klinika kelmagan bemor tufayli bo'sh qolgan vaqtdan pul yo'qotadi.

### 1.2. Maqsad

ClinicQueue — **klinikaning ichki navbat "miya"si**: bron qilganlar va navbatsiz kelganlarni bitta jonli navbatda boshqaradigan, kutish vaqtini va kelmay qolish xavfini bashorat qiladigan, bemor bilan Telegram orqali (o'zbek va rus tilida) muloqot qiladigan tizim.

### 1.3. Farqlovchi xususiyatlar

| # | Xususiyat | Mazmuni |
|---|-----------|---------|
| 1 | Aralash jonli navbat | Bron qilganlar va navbatsiz kelganlar bitta ro'yxatda, real vaqtda |
| 2 | Bashorat | Kutish vaqti va kelmay qolish xavfi — bo'sh vaqt oldindan to'ldiriladi |
| 3 | Telegram + o'zbek tili | Ilova o'rnatmasdan, matn yoki ovoz bilan yozilish |

ClinicQueue **katalog emas** (DMED, ZorDoc, Med24 kabi). Katalog bemorni klinikaga olib keladi; ClinicQueue klinikaning ichida, kun davomida ishlaydi.

### 1.4. Muvaffaqiyat ko'rsatkichlari (KPI)

| KPI | O'lchash usuli | Pilot maqsadi |
|-----|----------------|---------------|
| Kelmay qolish ulushi | `no_show / (completed + no_show)` | Pilotdan oldingi holatdan past |
| To'ldirilgan bo'shagan slotlar | bekor qilingan slotlardan qayta band qilinganlar ulushi | ≥ 30% |
| Botda yozilish vaqti | `/start` dan tasdiqgacha mediana | ≤ 60 soniya |
| Kutish vaqti bashorati xatosi | |bashorat − haqiqiy| (MAE) | ≤ 10 daqiqa |
| Registratorga qo'ng'iroqlar | registrator so'rovi bo'yicha | kamayish |

### 1.5. Doira (scope)

**Kiradi:** bitta yoki bir nechta klinika, shifokorlar, xizmatlar, ish jadvallari, slot hisoblash, Telegram bot, registrator/shifokor paneli, kutish zali ekrani, eslatmalar, kutish ro'yxati, statistika, AI qatlami.

**Kirmaydi (MVP'da):** elektron tibbiy karta, tashxis va kasallik tarixi, onlayn to'lov (Click/Payme — keyingi bosqich g'oyasi), mobil ilova, sug'urta integratsiyasi.

---

## 2. Atamalar lug'ati

| Atama | Ma'nosi |
|-------|---------|
| **Navbat (Appointment)** | Bemor, shifokor, xizmat va vaqtni bog'lovchi yozuv. Tizimning markaziy obyekti |
| **Slot** | Shifokorda xizmat ko'rsatish mumkin bo'lgan bo'sh vaqt oralig'i. **Bazada saqlanmaydi — hisoblanadi** |
| **Ish jadvali (WorkSchedule)** | Shifokorning hafta kuni bo'yicha ish vaqti va tanaffuslari |
| **Navbatsiz bemor (walk-in)** | Oldindan yozilmasdan klinikaga kelgan bemor |
| **Check-in** | Bemorning klinikaga kelganini qayd etish (`arrived` holati) |
| **Holat (status)** | Navbatning hayot siklidagi bosqichi (7 ta) |
| **Kutish ro'yxati (waitlist)** | Band kunga/shifokorga yozila olmagan, bo'shagan slotni kutayotgan bemorlar |
| **No-show** | Bemor kelmay qolgan navbat (`no_show` holati) |
| **Registrator** | Klinika qabulxonasi xodimi |

---

## 3. Ishtirokchilar va rollar

### 3.1. Ehtiyojlar

| Ishtirokchi | Asosiy ehtiyoj | Kutadigan funksiyalar |
|-------------|----------------|------------------------|
| **Bemor** | Tez va aniq | 1 daqiqada yozilish; qachon kirishini bilish; eslatma olish |
| **Registrator** | Kam qo'ng'iroq | Bitta ekranda bugungi navbat; navbatsiz kelganni qo'shish; bekor qilinganni ko'rish |
| **Shifokor** | Bo'sh oynasiz kun | Kim keladi, nima bilan; keyingi bemor tayyor; o'z jadvalini boshqarish |
| **Klinika egasi (to'lovchi)** | Ko'proq qabul | Kam kelmay qolish; shifokorlar yuklamasi; kunlik statistika |

> Bemor foydalanadi, lekin klinika pul to'laydi. Har bir funksiya egasi uchun qanday foyda berishini aytib berish SHART.

### 3.2. Tizim rollari va ruxsatlar

| Ruxsat | Super admin | Klinika egasi | Registrator | Shifokor | Bemor (bot) |
|--------|:-:|:-:|:-:|:-:|:-:|
| Klinikalarni yaratish | ✅ | — | — | — | — |
| Klinika sozlamalari | ✅ | ✅ | — | — | — |
| Xodimlarni boshqarish | ✅ | ✅ | — | — | — |
| Shifokor, xizmat CRUD | ✅ | ✅ | 👁 | — | 👁 (ro'yxat) |
| Ish jadvalini o'zgartirish | ✅ | ✅ | ✅ | ✅ (o'ziniki) | — |
| Bugungi navbatni ko'rish | ✅ | ✅ | ✅ (barcha) | ✅ (o'ziniki) | — |
| Navbat yaratish | ✅ | ✅ | ✅ | — | ✅ (o'ziga) |
| Check-in (`arrived`) | ✅ | ✅ | ✅ | — | ✅ (QR orqali) |
| Qabulni boshlash/yakunlash | — | — | — | ✅ | — |
| Bekor qilish / ko'chirish | ✅ | ✅ | ✅ | — | ✅ (o'zinikini) |
| `no_show` belgilash | ✅ | ✅ | ✅ | ✅ | — |
| Bemor telefon raqami | ✅ | ✅ | ✅ | ❌ (faqat ism) | ✅ (o'ziniki) |
| Statistika | ✅ | ✅ | qisman (bugun) | o'ziniki | — |
| AI xavf belgisini ko'rish | ✅ | ✅ | ✅ | — | ❌ |

- **FR-001 [MVP]** Har bir xodim (`StaffProfile`) aniq bitta klinikaga va bitta rolga bog'lanadi.
- **FR-002 [MVP]** Barcha so'rovlar klinika bo'yicha izolyatsiya qilinadi: xodim faqat o'z klinikasining ma'lumotini ko'radi (multi-tenant filtr har bir querysetda SHART).

---

## 4. Arxitektura va texnologiyalar

### 4.1. Asosiy qoida

**Bitta "miya" — bir nechta ekran.** Barcha biznes-mantiq markazda — Django'da. Bot, admin panel va TV ekran faqat "ko'rsatadi va so'raydi". Ertaga mobil ilova yoki sayt qo'shilsa, mantiq qayta yozilmaydi.

```
 ┌──────────────────┐                              ┌──────────────────┐
 │  Telegram bot    │                              │   PostgreSQL     │
 │  bemor · aiogram │──┐                       ┌──▶│ navbatlar, tarix │
 └──────────────────┘  │   ┌───────────────┐   │   └──────────────────┘
 ┌──────────────────┐  │   │ Django + DRF  │   │   ┌──────────────────┐
 │  Admin panel     │──┼──▶│ API · qoidalar│───┼──▶│  Celery + Redis  │
 │ registr.·shifok. │  │   │ slotlar       │   │   │ eslatmalar       │
 └──────────────────┘  │   │ holat mashina │   │   └──────────────────┘
 ┌──────────────────┐  │   └───────────────┘   │   ┌──────────────────┐
 │ Kutish zali (TV) │──┘                       └──▶│   AI xizmati     │
 │  jonli navbat    │                              │ LLM · bashorat   │
 └──────────────────┘                              └──────────────────┘
```

### 4.2. Texnologiyalar steki

| Qatlam | Texnologiya | Izoh |
|--------|-------------|------|
| Til | Python 3.12+ | |
| Backend | Django 6.1, Django REST Framework | `clinicqueue` loyihasi |
| Ma'lumotlar bazasi | PostgreSQL 16+ | `btree_gist` kengaytmasi SHART (bandlik cheklovi uchun) |
| Navbat/kesh | Redis 7+ | Celery broker, Channels layer, kesh |
| Fon vazifalari | Celery + Celery Beat | eslatmalar, vaqtli vazifalar |
| Real vaqt | Django Channels (WebSocket) | [V2] kutish zali, jonli panel; MVP'da 10 s polling MUMKIN |
| Telegram bot | aiogram 3.x | Bot alohida jarayon; ma'lumotni **faqat API orqali** oladi |
| Admin/registrator UI | Django templates + HTMX (yoki Django admin kengaytmasi) | Tez ishlab chiqish uchun |
| Autentifikatsiya | Session (panel), Token/JWT (bot servisi uchun service token) | |
| AI | Tool-calling qo'llab-quvvatlaydigan LLM; STT (nutq → matn); scikit-learn | |
| Konteyner | Docker, docker-compose | |
| Monitoring | Sentry, strukturali loglar | |

### 4.3. Django ilovalari (apps) tuzilmasi

```
clinicqueue/              # loyiha sozlamalari (settings, urls, asgi, wsgi, celery)
apps/
  accounts/               # User, StaffProfile, rollar, ruxsatlar
  clinics/                # Clinic, Doctor, Service, WorkSchedule, ScheduleException
  patients/               # Patient, Consent
  appointments/           # Appointment, StatusTransition, slot hisoblash, holat mashinasi
  notifications/          # Reminder, Telegram xabar jo'natish, Celery vazifalari
  waitlist/               # WaitlistEntry, bo'shagan slot taklifi
  feedback/               # Feedback (baho)
  analytics/              # statistika, hisobotlar
  ai/                     # kutish bashorati, no-show xavfi, AI registrator, yo'naltirish
  display/                # kutish zali ekrani
bot/                      # aiogram bot (alohida jarayon)
```

- **FR-003 [MVP]** Biznes-mantiq `services.py` modullarida yoziladi (view, bot, admin uni chaqiradi). View ichida mantiq yozish TAQIQLANADI.

---

## 5. Ma'lumotlar modeli

### 5.1. ER sxemasi (yadro — 6 jadval)

```
Clinic 1───* Doctor 1───* WorkSchedule
              │  *
              │  └───* Service (M2M: shifokor qaysi xizmatlarni ko'rsatadi)
              │
              1
              *
         Appointment *───1 Patient
              *
              1
           Service
```

Asosiy jadval — **Appointment**: bemor, shifokor, xizmat va vaqtni bog'laydi. **Slot alohida jadvalda saqlanmaydi.**

### 5.2. Modellar va maydonlar

Barcha modellarda: `id`, `created_at`, `updated_at`. Vaqtlar `DateTimeField` (timezone-aware, `Asia/Tashkent`).

#### Clinic — klinika [MVP]
| Maydon | Turi | Majburiy | Izoh |
|--------|------|:-:|------|
| name | Char(200) | ✅ | |
| address | Char(300) | ✅ | |
| phone | Char(20) | ✅ | E.164 formatida |
| latitude, longitude | Decimal(9,6) | — | Tasdiq xabaridagi xarita uchun |
| timezone | Char(50) | ✅ | default `Asia/Tashkent` |
| telegram_bot_token | Encrypted Char | — | [V2] har klinikaga alohida bot |
| booking_horizon_days | PositiveInt | ✅ | Necha kun oldinga yozish mumkin (default 14) |
| min_booking_notice_min | PositiveInt | ✅ | Hozirdan kamida necha daqiqa keyin (default 30) |
| cancel_deadline_min | PositiveInt | ✅ | Bemor qabulgacha necha daqiqa qolganda bekor qila oladi (default 60) |
| no_show_grace_min | PositiveInt | ✅ | Kelmasa necha daqiqadan keyin `no_show` (default 15) |
| is_active | Bool | ✅ | |

#### Doctor — shifokor [MVP]
| Maydon | Turi | Majburiy | Izoh |
|--------|------|:-:|------|
| clinic | FK Clinic | ✅ | |
| user | O2O User | — | Shifokor panelga kirishi uchun |
| full_name | Char(150) | ✅ | |
| specialty | FK Specialty | ✅ | Mutaxassislik (masalan, stomatolog-terapevt) |
| room | Char(20) | ✅ | Xona raqami ("3-xona") |
| services | M2M Service | ✅ | Ko'rsatadigan xizmatlari |
| photo | Image | — | |
| is_active | Bool | ✅ | |

#### Specialty — mutaxassislik [MVP]
`name_uz`, `name_ru`, `keywords` (JSON — AI yo'naltirish uchun [AI]).

#### Service — xizmat [MVP]
| Maydon | Turi | Majburiy | Izoh |
|--------|------|:-:|------|
| clinic | FK Clinic | ✅ | |
| name_uz, name_ru | Char(200) | ✅ | |
| price | Decimal(12,2) | — | so'm |
| duration_min | PositiveSmallInt | ✅ | Davomiyligi, masalan 30 |
| is_active | Bool | ✅ | |

#### WorkSchedule — ish jadvali [MVP]
| Maydon | Turi | Majburiy | Izoh |
|--------|------|:-:|------|
| doctor | FK Doctor | ✅ | |
| weekday | SmallInt (0–6) | ✅ | 0 = dushanba |
| start_time, end_time | Time | ✅ | masalan 09:00–14:00; `start < end` CHECK |
| break_start, break_end | Time | — | Tanaffus; ikkalasi birga yoki ikkalasi bo'sh |
| unique | (doctor, weekday) | | Bir kunga bitta jadval (MVP) |

#### ScheduleException — jadval istisnosi [MVP]
Ta'til, kasallik, bayram yoki bir martalik o'zgarish: `doctor`, `date`, `is_day_off`, `start_time`, `end_time`, `reason`.

#### Patient — bemor [MVP]
| Maydon | Turi | Majburiy | Izoh |
|--------|------|:-:|------|
| full_name | Char(150) | ✅ | |
| phone | Char(20) | ✅ | unique; "Kontakt yuborish" orqali |
| telegram_id | BigInt | — | unique, nullable (walk-in bemorlarda bo'lmasligi mumkin) |
| language | Char(2) | ✅ | `uz` / `ru` |
| consent_given_at | DateTime | — | Rozilik vaqti (bot orqali yozilishda SHART) |
| no_show_count | PositiveInt | ✅ | Denormalizatsiya, AI uchun |

> MVP'da faqat ism, telefon va xizmat saqlanadi. **Tashxis va kasallik tarixi saqlanmaydi.**

#### Appointment — navbat [MVP]
| Maydon | Turi | Majburiy | Izoh |
|--------|------|:-:|------|
| clinic | FK Clinic | ✅ | |
| patient | FK Patient | ✅ | |
| doctor | FK Doctor | ✅ | |
| service | FK Service | ✅ | |
| start_at | DateTime | ✅ | |
| end_at | DateTime | ✅ | `start_at + service.duration_min` |
| status | Char (choices) | ✅ | 7 holat, §6.2 |
| source | Char | ✅ | `bot`, `registrar`, `walk_in`, `ai_bot`, `web` [V2] |
| queue_number | PositiveInt | — | Kunlik tartib raqami (walk-in va ekran uchun) |
| booked_at | DateTime | ✅ | |
| confirmed_at | DateTime | — | |
| arrived_at | DateTime | — | |
| started_at | DateTime | — | |
| completed_at | DateTime | — | |
| cancelled_at | DateTime | — | |
| no_show_at | DateTime | — | |
| cancelled_by | Char | — | `patient`, `staff`, `system` |
| cancel_reason | Char(200) | — | |
| reminder_response | Char | — | `confirmed`, `reschedule`, `cancel`, `none` — AI uchun |
| no_show_risk | SmallInt (0–100) | — | [AI] |
| predicted_wait_min | SmallInt | — | [AI] oxirgi bashorat |
| rescheduled_from | FK self | — | Ko'chirilgan bo'lsa, eski navbat |
| note | Char(300) | — | Registrator izohi (tibbiy bo'lmagan) |

**Cheklovlar (SHART):**
- `CHECK (end_at > start_at)`.
- **PostgreSQL ExclusionConstraint**: bitta shifokorda faol navbatlar vaqti kesishmasligi kerak:
  ```python
  ExclusionConstraint(
      name="no_overlapping_active_appointments",
      expressions=[
          ("doctor", RangeOperators.EQUAL),
          (TsTzRange("start_at", "end_at", RangeBoundary()), RangeOperators.OVERLAPS),
      ],
      condition=~Q(status__in=["cancelled", "no_show"]),
  )
  ```
  (`btree_gist` kengaytmasi migratsiyada yoqiladi.)
- Indekslar: `(doctor, start_at)`, `(clinic, status, start_at)`, `(patient, start_at)`.

#### AppointmentStatusLog — holat o'tishlari tarixi [MVP]
`appointment`, `from_status`, `to_status`, `changed_at`, `changed_by` (User nullable), `actor_type` (`patient`/`staff`/`system`/`ai`).
> Har bir o'tish vaqti saqlanadi: "keldi 10:05, qabul 10:12, tugadi 10:31". **Bu vaqtlar — AI uchun xom ashyo.**

#### Reminder — eslatma [MVP]
`appointment`, `kind` (`24h`, `2h` [V2], `extra_risk` [AI], `wait_15min`), `scheduled_for`, `sent_at`, `status` (`pending/sent/failed/cancelled`), `telegram_message_id`.

#### WaitlistEntry — kutish ro'yxati [V2]
`clinic`, `patient`, `service`, `doctor` (nullable = farqi yo'q), `date_from`, `date_to`, `time_from`, `time_to`, `status` (`waiting/offered/accepted/expired/cancelled`), `offered_slot_start`, `offer_expires_at`, `priority_score` [AI].

#### Feedback — fikr [MVP]
`appointment` (O2O), `rating` (1–5), `comment` (Char 500), `created_at`.

#### StaffProfile — xodim [MVP]
`user` (O2O), `clinic`, `role` (`owner`, `registrar`, `doctor`), `phone`.

#### AIConversation / AIMessage — AI registrator jurnali [AI]
`patient`, `channel`, `messages` (rol, matn, tool chaqiruvlari), `result_appointment`, `tokens_used`. Shaxsiy ma'lumotlar maskalanadi (§12).

---

## 6. Asosiy biznes-qoidalar (tizim yadrosi)

### 6.1. Slot hisoblash

> **Bo'sh vaqt saqlanmaydi — u har safar hisoblanadi.**
> `bo'sh = ish jadvali − band navbatlar − tanaffus − istisnolar`

Agar slotlar oldindan jadvalga yozib qo'yilsa, shifokor jadvali o'zgarganda hammasi buziladi. Shuning uchun slot — ish jadvali, xizmat davomiyligi va mavjud navbatlardan hisoblanadigan narsa.

- **BR-001 [MVP]** Funksiya imzosi: `get_free_slots(doctor, date, service) -> list[datetime]` — `apps/appointments/services/slots.py`.
- **BR-002** Algoritm:
  1. Sananing hafta kuni bo'yicha `WorkSchedule` olinadi. Yo'q bo'lsa yoki `ScheduleException.is_day_off` — bo'sh ro'yxat.
  2. `ScheduleException` vaqtlari bo'lsa, ular jadvalni almashtiradi.
  3. `vaqt = start_time`; `vaqt + duration <= end_time` bo'lguncha:
     - agar `[vaqt, vaqt+duration)` tanaffus bilan kesishmasa VA faol navbat bilan kesishmasa → slot;
     - `vaqt += qadam`.
  4. Qadam (step) = `service.duration_min` (MVP). [V2] klinika sozlamasida 5/10/15 daqiqa qadam.
  5. Bugungi sana uchun: `hozir + min_booking_notice_min` dan oldingi slotlar chiqarilmaydi.
  6. `booking_horizon_days` dan keyingi sanalar uchun bo'sh ro'yxat.
- **BR-003** Faol navbat = holati `cancelled` va `no_show` dan boshqa navbat.
- **BR-004** "Shifokor farqi yo'q" tanlansa: xizmatni ko'rsatadigan barcha faol shifokorlar slotlari birlashtiriladi; bir vaqtga bir nechta shifokor bo'lsa, **eng kam yuklangan** shifokor tanlanadi.

```python
# bo'sh = ish jadvali − band − tanaffus
def bosh_slotlar(shifokor, sana, xizmat):
    vaqt = jadval.boshlanish
    while vaqt + xizmat.davomiylik <= jadval.tugash:
        if not band(vaqt): yield vaqt
        vaqt += xizmat.davomiylik
```

### 6.2. Navbat holatlari mashinasi (state machine)

Har bir navbat 7 ta holatdan o'tishi mumkin:

| Kod | Nomi (uz) | Kim o'tkazadi |
|-----|-----------|---------------|
| `booked` | Band qilindi | bemor (bot), registrator |
| `confirmed` | Tasdiqlandi | bemor ("Kelaman" tugmasi), registrator |
| `arrived` | Keldi | registrator, bemor (QR) |
| `in_progress` | Qabulda | shifokor |
| `completed` | Yakunlandi | shifokor |
| `cancelled` | Bekor qilindi | bemor, registrator, tizim |
| `no_show` | Kelmadi | registrator, shifokor, tizim |

```
 booked ──▶ confirmed ──▶ arrived ──▶ in_progress ──▶ completed
   │  │         │  │
   │  │         │  └──▶ no_show
   │  └─────────┼──────▶ no_show
   └──▶ cancelled ◀──┘
   └──────────────────▶ arrived  (eslatmaga javob bermay kelgan bemor)
```

**BR-010 [MVP] Ruxsat etilgan o'tishlar (boshqasi taqiqlanadi):**

| Dan → Ga | Shart |
|----------|-------|
| booked → confirmed | |
| booked → arrived | Bemor tasdiqlamay kelgan |
| booked → cancelled | Bemor uchun: `cancel_deadline_min` dan oldin |
| booked → no_show | `start_at + no_show_grace_min` o'tgan |
| confirmed → arrived | |
| confirmed → cancelled | Bemor uchun: `cancel_deadline_min` dan oldin |
| confirmed → no_show | `start_at + no_show_grace_min` o'tgan |
| arrived → in_progress | Shu shifokorda boshqa `in_progress` navbat yo'q |
| in_progress → completed | |

- **BR-011** `completed`, `cancelled`, `no_show` — **yakuniy holatlar**; ulardan chiqib bo'lmaydi (masalan, "Yakunlandi" → "Bekor qilindi" TAQIQLANADI).
- **BR-012** Har bir o'tish: (a) navbatdagi tegishli `*_at` maydonni to'ldiradi; (b) `AppointmentStatusLog` yozuvini yaratadi; (c) `appointment_status_changed` signal/hodisa chiqaradi (eslatma, ekran, AI qayta hisoblash shunga obuna).
- **BR-013** O'tish faqat bitta servis funksiyasi orqali: `transition(appointment, to_status, actor)`. Noto'g'ri o'tish `InvalidTransition` xatosini qaytaradi (API'da HTTP 409).
- **BR-014** `cancelled`/`no_show` ga o'tganda slot avtomatik bo'shaydi (hisoblash orqali) va [V2] kutish ro'yxatiga taklif jo'natiladi.
- **BR-015** `no_show` ga o'tganda `Patient.no_show_count += 1`.
- **BR-016** Ko'chirish (reschedule) = yangi navbat yaratish + eskisini `cancelled` (`cancelled_by=patient`, `cancel_reason="rescheduled"`) **bitta tranzaksiyada**; yangi navbatda `rescheduled_from` to'ldiriladi.

### 6.3. Ikki bemor bir vaqtni olsa (race condition)

> Ikkalasi bir soniyada 09:30 ni bosdi. **Baza darajasida himoya kerak.**

- **BR-020 [MVP]** Navbat yaratish `transaction.atomic()` ichida:
  1. `Doctor` qatori `select_for_update()` bilan qulflanadi;
  2. slot hali bo'shligi qayta tekshiriladi;
  3. navbat yaratiladi.
- **BR-021** Ikkinchi himoya qatlami — §5.2 dagi `ExclusionConstraint`. `IntegrityError` ushlanib, foydalanuvchiga "Bu vaqt hozirgina band bo'ldi, boshqa vaqtni tanlang" xabari va yangilangan slotlar ro'yxati qaytariladi (HTTP 409).
- **BR-022** Bir bemor bir vaqtning o'zida kesishadigan ikki faol navbatga ega bo'la olmaydi (servis darajasida tekshiriladi).
- **BR-023** Bir bemorda bir klinikada bir vaqtda maksimal faol kelajak navbatlar soni — 3 (spamdan himoya; klinika sozlamasi).

### 6.4. Navbatsiz bemor (walk-in)

- **BR-030 [MVP]** Registrator walk-in bemorni qo'shganda tizim **eng yaqin bo'sh oynani** (bugun, tanlangan shifokor, xizmat davomiyligi) taklif qiladi; registrator tasdiqlaydi.
- **BR-031** Bo'sh oyna yo'q bo'lsa — kun oxiridagi navbatdan keyin qo'yish yoki registrator qo'lda vaqt tanlashi mumkin (kesishmasdan).
- **BR-032** Walk-in navbat darhol `arrived` holatida yaratiladi (`source=walk_in`), `booked_at = confirmed_at = arrived_at = hozir`.
- **BR-033** Walk-in bemor uchun telefon raqami SHART, ism SHART; `telegram_id` bo'lmasligi mumkin. Telefon bo'yicha mavjud bemor topilsa — qayta yaratilmaydi.

### 6.5. Jonli navbat tartibi

- **BR-040 [MVP]** Shifokorning bugungi navbati `start_at` bo'yicha tartiblanadi. Joriy qabul — `in_progress`; "Keyingi" — `arrived` holatidagi eng erta `start_at`.
- **BR-041** Erta kelgan bemor o'z vaqtidan oldin qabulga kira oladi, agar shifokor bo'sh bo'lsa va oldingi navbat egasi hali `arrived` bo'lmasa (shifokor/registrator qarori).
- **BR-042** `queue_number` — klinika+kun bo'yicha ketma-ket raqam; kutish zali ekranida ko'rsatiladi (ism o'rniga yoki ism bilan, §12).

### 6.6. Kutish vaqti (oddiy formula)

- **BR-050 [MVP]**
  `kutish ≈ joriy qabulning qolgan vaqti + oldindagilar soni × shifokorning o'rtacha qabul vaqti`
  - joriy qabulning qolgan vaqti = `max(0, o'rtacha − (hozir − started_at))`;
  - o'rtacha = shifokor+xizmat bo'yicha oxirgi 30 kunlik `completed_at − started_at` medianasi; ma'lumot yetarli bo'lmasa (< 10 ta) — `service.duration_min`.
  - Misol: Dr. Aliyev, o'rtacha 18 daq; joriy qabulga 7 daq qoldi; oldinda 1 kishi → `7 + 1 × 18 ≈ 25 daq`.
- **BR-051** Har check-in, qabul boshlanishi va yakunida qayta hisoblanadi.

---

## 7. Funksional talablar

> Modullar **ishlab chiqish ketma-ketligida** keltirilgan.

### 7.1. Autentifikatsiya va xodimlar
- **FR-010 [MVP]** Xodim login/parol bilan panelga kiradi; sessiya 12 soat.
- **FR-011 [MVP]** Klinika egasi registrator va shifokor akkauntlarini yaratadi, bloklaydi, parolni tiklaydi.
- **FR-012 [MVP]** Rolga qarab menyu va sahifalar ko'rsatiladi (§3.2).
- **FR-013 [V2]** Parolni tiklash SMS/Telegram orqali; 2FA egasi uchun.

### 7.2. Klinika sozlamalari
- **FR-020 [MVP]** Klinika ma'lumotlari: nom, manzil, telefon, xarita koordinatalari.
- **FR-021 [MVP]** Yozilish qoidalari: `booking_horizon_days`, `min_booking_notice_min`, `cancel_deadline_min`, `no_show_grace_min`.
- **FR-022 [MVP]** Bayram/dam olish kunlarini klinika darajasida belgilash (barcha shifokorlarga `ScheduleException`).

### 7.3. Mutaxassisliklar va xizmatlar
- **FR-030 [MVP]** Xizmat CRUD: nom (uz/ru), narx, davomiylik, faollik.
- **FR-031 [MVP]** Xizmat o'chirilmaydi, faqat nofaol qilinadi (tarix buzilmasligi uchun).
- **FR-032 [MVP]** Mutaxassisliklar ro'yxati (uz/ru).

### 7.4. Shifokorlar va ish jadvali
- **FR-040 [MVP]** Shifokor CRUD: ism, mutaxassislik, xona, xizmatlar, foto, faollik.
- **FR-041 [MVP]** Haftalik ish jadvali: har kun uchun ish vaqti va tanaffus; haftalik jadval tahrirlash ekrani.
- **FR-042 [MVP]** Istisnolar: ta'til/kasallik (oraliq sanalar), bir martalik o'zgargan ish vaqti.
- **FR-043 [MVP]** Jadval o'zgarganda kelajakdagi faol navbatlar yangi jadvalga to'g'ri kelmasa — **ogohlantirish va ro'yxat** ko'rsatiladi; saqlash faqat tasdiqdan keyin; ta'sirlangan bemorlarga ko'chirish taklifi bot orqali jo'natiladi.
- **FR-044 [MVP]** Shifokor o'z jadvalini ko'radi va (egasi ruxsat bersa) o'zgartira oladi.

### 7.5. Bemorni ro'yxatdan o'tkazish (bot)
- **FR-050 [MVP]** `/start` → til tanlash (O'zbekcha / Русский).
- **FR-051 [MVP]** Shaxsiy ma'lumotlarni qayta ishlashga **rozilik** so'raladi (matn + "Roziman" tugmasi). Rozilisiz yozilish mumkin emas. Rozilik vaqti saqlanadi.
- **FR-052 [MVP]** Telefon raqami **"Kontakt yuborish"** tugmasi orqali olinadi (qo'lda kiritish taqiqlanadi — faqat o'z raqami). Ism Telegram profilidan taklif qilinadi, tahrirlash mumkin.
- **FR-053 [MVP]** Telefon bo'yicha mavjud bemor (masalan, avval walk-in bo'lgan) topilsa — `telegram_id` unga bog'lanadi.

### 7.6. Yozilish (booking) oqimi
Ketma-ketlik: **Xizmat → Shifokor → Kun va vaqt → Telefon → Tasdiq**.
- **FR-060 [MVP]** Xizmatlar ro'yxati (narx va davomiylik bilan) inline tugmalarda.
- **FR-061 [MVP]** Tanlangan xizmatni ko'rsatadigan shifokorlar + **"Farqi yo'q"** varianti.
- **FR-062 [MVP]** Kunlar: `booking_horizon_days` ichida, faqat kamida bitta bo'sh slot bor kunlar faol.
- **FR-063 [MVP]** Vaqtlar: **faqat bo'sh slotlar** (§6.1).
- **FR-064 [MVP]** Telefon (agar hali olinmagan bo'lsa).
- **FR-065 [MVP]** Tasdiq ekrani: xizmat, shifokor, xona, sana/vaqt, narx → "Tasdiqlash" / "O'zgartirish". Tasdiqlangach navbat `booked` holatida yaratiladi.
- **FR-066 [MVP]** Tasdiq xabari: manzil, **xarita (location)**, "Mening navbatlarim" tugmasi.
- **FR-067 [MVP]** Slot band bo'lib qolsa (race) — §6.3 BR-021 xabari va yangi vaqtlar.
- **FR-068 [MVP]** Registrator ham paneldan shu qoidalar bilan navbat yaratadi (`source=registrar`), telefon qo'ng'irog'i bo'yicha.
- **FR-069 [MVP]** "Orqaga" tugmasi har qadamda; suhbat holati 30 daqiqa saqlanadi.

### 7.7. Mening navbatlarim, bekor qilish, ko'chirish
- **FR-070 [MVP]** "Mening navbatlarim": kelajakdagi faol navbatlar ro'yxati.
- **FR-071 [MVP]** Bekor qilish: tasdiq so'raladi; `cancel_deadline_min` dan keyin bot bekor qilmaydi va klinika telefonini ko'rsatadi.
- **FR-072 [MVP]** Ko'chirish: shu xizmat/shifokor uchun yangi kun-vaqt tanlash → §6.2 BR-016.
- **FR-073 [MVP]** Bekor qilingan slot darhol boshqalarga bo'sh ko'rinadi.

### 7.8. Eslatmalar va bildirishnomalar
- **FR-080 [MVP]** **24 soat oldin** eslatma: "Ertaga 10:30 da Dr. Aliyev." + 3 tugma: **[Kelaman] [Ko'chirish] [Bekor]**.
  - Kelaman → `confirmed`, `reminder_response=confirmed`;
  - Ko'chirish → FR-072 oqimi;
  - Bekor → FR-071 oqimi.
  - Javob berilmasa `reminder_response=none` (AI uchun).
- **FR-081 [MVP]** Navbat qabulga 24 soatdan kam qolganda yaratilgan bo'lsa — 24h eslatma yuborilmaydi (yaratilganda `confirmed` emas, `booked` qoladi).
- **FR-082 [MVP]** Navbat bekor/ko'chirilsa — rejalashtirilgan eslatmalar bekor qilinadi.
- **FR-083 [V2]** **2 soat oldin** eslatma + xarita.
- **FR-084 [MVP]** **Qabul kuni**, check-in'dan keyin: "Sizdan oldin N kishi. Taxminan M daqiqadan keyin kiring." — o'zgarganda yangilanadi (xabarni tahrirlash, spam emas).
- **FR-085 [MVP]** "15 daqiqa qoldi — yo'lga chiqing" (agar bemor hali `arrived` emas va bashorat ≤ 15 daq).
- **FR-086 [MVP]** **Qabuldan keyin** (yakunlangach 30 daq): "Qabul qanday o'tdi?" — 1–5 baho, ixtiyoriy izoh, "Keyingi qabulga yozilish" tugmasi.
- **FR-087 [MVP]** Shifokor jadvali o'zgarganda / klinika bekor qilganda bemorga xabar va ko'chirish taklifi.
- **FR-088 [MVP]** Bildirishnomalar tinch soatlarda (22:00–08:00) yuborilmaydi (ertalabga suriladi), qabul kunidagi navbat xabarlari bundan mustasno.
- **FR-089 [MVP]** Telegram xatosida (bloklangan bot va h.k.) qayta urinish 3 marta, keyin `failed`; registrator panelida "eslatma yetmadi" belgisi.

### 7.9. Check-in
- **FR-090 [MVP]** Registrator panelida **"Keldi"** tugmasi — bitta bosish.
- **FR-091 [MVP]** Bemorning botdagi navbat kartasida **QR kod** (imzolangan token, faqat shu kun amal qiladi). Registrator uni skaner qiladi yoki bemor klinikadagi QR'ni skaner qiladi [V2] → `arrived`.
- **FR-092 [MVP]** Check-in'dan keyin bemorga FR-084 xabari yuboriladi.

### 7.10. Registrator ekrani (bugungi jonli navbat)
Ekran tuzilmasi (slayd 8):
```
Bugun · Dr. Aliyev · 3-xona
8 ta navbat · 2 tasi keldi · o'rtacha qabul 19 daq
10:00  Karimova M.     [Qabulda]
10:30  Rahimov A.      Keldi        [Qabulga →]
11:00  Yo'ldosheva S.  Tasdiqlandi  [Keldi]
11:30  Tursunov B.     AI: kelmasligi mumkin   ← qizil qator
[+ Navbatsiz bemor qo'shish]
```
- **FR-100 [MVP]** Barcha shifokorlar (tablar yoki ustunlar) bo'yicha bugungi navbat; shifokor filtri.
- **FR-101 [MVP]** Har qatorda: vaqt, bemor ismi, telefon, xizmat, holat, kontekst tugmasi (holatga qarab bitta asosiy harakat: Keldi / Qabulga → / ...).
- **FR-102 [MVP]** Sarlavha statistikasi: navbatlar soni, kelganlar, o'rtacha qabul vaqti.
- **FR-103 [MVP]** **"+ Navbatsiz bemor qo'shish"** → telefon, ism, xizmat, shifokor → eng yaqin bo'sh oyna (§6.4).
- **FR-104 [MVP]** Bekor qilingan va `no_show` navbatlar alohida (yig'iladigan) blokda; bekor qilingan slot "bo'sh" deb ko'rsatiladi.
- **FR-105 [MVP]** Ekran avtomatik yangilanadi (MVP: 10 s polling; V2: WebSocket).
- **FR-106 [MVP]** Navbat yaratish, bekor qilish, ko'chirish, `no_show` belgilash, izoh qo'shish.
- **FR-107 [MVP]** Bemorni telefon/ism bo'yicha qidirish va uning navbatlar tarixi (holatlar, tibbiy ma'lumotsiz).
- **FR-108 [AI]** Xavfli navbatlar **qizil qator** bilan ("AI: kelmasligi mumkin") — registrator qo'shimcha qo'ng'iroq qiladi.
- **FR-109 [MVP]** Kun/hafta kalendar ko'rinishi (shifokorlar × vaqt), bo'sh oynalar ko'rinadi.

### 7.11. Shifokor ekrani
- **FR-110 [MVP]** O'z bugungi navbati: vaqt, ism, xizmat, holat. Telefon ko'rinmaydi.
- **FR-111 [MVP]** "Keyingi bemor" kartasi va **"Qabulni boshlash"** (`arrived → in_progress`), **"Yakunlash"** (`in_progress → completed`) tugmalari.
- **FR-112 [MVP]** Bemorni chaqirish: "Qabulni boshlash" bosilganda kutish zali ekranida "Keyingi: Rahimov A. — 3-xona" chiqadi.
- **FR-113 [MVP]** Ertangi va haftalik jadvalni ko'rish.
- **FR-114 [MVP]** Planshet/telefonda qulay (responsive), tugmalar katta.

### 7.12. Kutish zali ekrani (TV)
- **FR-120 [V2]** Maxsus URL (`/display/<clinic_token>/`), loginsiz, faqat o'qish uchun token bilan.
- **FR-121 [V2]** Ko'rsatadi: har xona uchun hozir qabuldagi raqam; **"Keyingi: Rahimov A. — 3-xona"**; navbatdagi 3–5 kishi.
- **FR-122 [V2]** Ism maxfiyligi: klinika sozlamasi — to'liq emas, "Rahimov A." yoki faqat `queue_number`.
- **FR-123 [V2]** Yangi chaqiruvda ovozli signal; WebSocket orqali jonli yangilanish; aloqa uzilsa avtomatik qayta ulanish.

### 7.13. Kutish ro'yxati (waitlist)
- **FR-130 [V2]** Bo'sh slot topilmasa bot taklif qiladi: "Bo'shagan vaqt chiqsa xabar beraymi?" → xizmat, shifokor (yoki farqi yo'q), sana oralig'i, kun qismi.
- **FR-131 [V2]** Slot bo'shaganda (bekor / no_show / ko'chirish) mos keladigan birinchi bemorga taklif: "[Olaman] [Kerak emas]"; taklif 15 daqiqa amal qiladi, keyin keyingisiga.
- **FR-132 [V2]** "Olaman" → BR-020 qoidasi bilan navbat yaratiladi.
- **FR-133 [AI]** Kimga birinchi taklif qilish — AI tanlaydi (§11.4).

### 7.14. Statistika va hisobotlar
- **FR-140 [MVP]** Kunlik: qabullar soni, holatlar bo'yicha taqsimot, no-show %, bekor qilinganlar %, walk-in soni.
- **FR-141 [V2]** Shifokor yuklamasi: ish vaqtidan band ulushi (%), o'rtacha qabul vaqti, o'rtacha kutish.
- **FR-142 [V2]** Davr bo'yicha (hafta/oy) grafiklar; to'ldirilgan bo'shagan slotlar soni; o'rtacha baho.
- **FR-143 [V2]** CSV/Excel eksport.
- **FR-144 [AI]** Ertangi yuklama prognozi (§11.6).

---

## 8. REST API spetsifikatsiyasi

Prefiks: `/api/v1/`. Format: JSON. Vaqt: ISO 8601, `+05:00`. Xatolar: `{"code": "...", "detail": "..."}`.
Bot servis tokeni bilan murojaat qiladi va bemorni `X-Telegram-User-Id` sarlavhasi orqali bildiradi.

| Metod | Yo'l | Rol | Vazifa | Bosqich |
|-------|------|-----|--------|---------|
| GET | `/clinics/{id}/` | hamma | Klinika ma'lumoti | MVP |
| GET | `/clinics/{id}/services/` | hamma | Faol xizmatlar | MVP |
| GET | `/clinics/{id}/doctors/?service=` | hamma | Xizmat bo'yicha shifokorlar | MVP |
| GET | `/slots/?doctor=&service=&date=` | hamma | Bo'sh slotlar (`doctor=any` mumkin) | MVP |
| GET | `/slots/days/?doctor=&service=&from=&to=` | hamma | Bo'sh sloti bor kunlar | MVP |
| POST | `/patients/` | bot, registrator | Bemor yaratish/topish (telefon bo'yicha upsert) | MVP |
| POST | `/patients/{id}/consent/` | bot | Rozilik | MVP |
| GET | `/patients/me/appointments/` | bot | Bemor navbatlari | MVP |
| POST | `/appointments/` | bot, registrator | Navbat yaratish (409 — band) | MVP |
| POST | `/appointments/walk-in/` | registrator | Navbatsiz bemor | MVP |
| GET | `/appointments/?date=&doctor=&status=` | xodim | Ro'yxat | MVP |
| GET | `/appointments/{id}/` | xodim, egasi-bemor | Tafsilot | MVP |
| POST | `/appointments/{id}/transition/` | rolga qarab | `{"to": "arrived"}` — holat o'tishi (409 — taqiqlangan) | MVP |
| POST | `/appointments/{id}/reschedule/` | bemor, registrator | `{"start_at": ...}` | MVP |
| POST | `/appointments/checkin-qr/` | registrator | QR token bo'yicha check-in | MVP |
| GET | `/appointments/{id}/wait-estimate/` | bemor, xodim | `{"ahead": 2, "minutes": 25}` | MVP |
| GET | `/queue/today/?doctor=` | xodim | Jonli navbat (ekran uchun) | MVP |
| POST | `/feedback/` | bot | Baho | MVP |
| CRUD | `/doctors/`, `/services/`, `/schedules/`, `/schedule-exceptions/` | egasi (+registrator jadval) | Boshqaruv | MVP |
| GET | `/stats/daily/?date=` | egasi, registrator | Kunlik statistika | MVP |
| GET | `/stats/doctors/?from=&to=` | egasi | Yuklama | V2 |
| CRUD | `/waitlist/` | bot, registrator | Kutish ro'yxati | V2 |
| POST | `/waitlist/{id}/accept/` | bot | Taklifni qabul qilish | V2 |
| WS | `/ws/queue/{clinic_id}/` | xodim, display | Jonli yangilanishlar | V2 |
| GET | `/display/{token}/` | token | Kutish zali ekrani | V2 |
| POST | `/ai/chat/` | bot | AI registrator xabari | AI |
| GET | `/ai/forecast/?date=` | egasi | Yuklama prognozi | AI |

- **FR-150 [MVP]** API OpenAPI (drf-spectacular) bilan hujjatlashtiriladi: `/api/schema/`, `/api/docs/`.
- **FR-151 [MVP]** Rate limit: bot so'rovlari bemor bo'yicha 30/daq; login 5/daq.

---

## 9. Telegram bot: suhbat oqimlari

**Nega Telegram:** O'zbekistonda deyarli hamma unda; ilova o'rnatish shart emas; "Kontakt yuborish" bilan telefon bir bosishda keladi.

### 9.1. Buyruqlar va asosiy menyu
| Buyruq / tugma | Vazifa |
|----------------|--------|
| `/start` | Til, rozilik, kontakt (birinchi marta), asosiy menyu |
| 📅 Qabulga yozilish | FR-060…FR-066 |
| 📋 Mening navbatlarim | FR-070 (har birida: QR, Ko'chirish, Bekor) |
| 📍 Manzil | Manzil, telefon, xarita |
| 🌐 Til | uz/ru |
| 💬 AI yordamchi [AI] | Erkin matn/ovoz bilan yozilish |

### 9.2. Holatlar (FSM, aiogram)
```
Start → Language → Consent → Contact → MainMenu
MainMenu → ChooseService → ChooseDoctor → ChooseDay → ChooseTime → Confirm → Done
MyAppointments → AppointmentCard → (Reschedule: ChooseDay → ChooseTime → Confirm) | (Cancel: ConfirmCancel)
```

### 9.3. Xabar shablonlari (uz)
- Tasdiq: "✅ Siz yozildingiz: {xizmat}, {shifokor}, {sana} {vaqt}, {xona}. Manzil: {manzil}." + location.
- 24 soat: "Ertaga {vaqt} da {shifokor}." [Kelaman] [Ko'chirish] [Bekor]
- Qabul kuni: "Sizdan oldin {n} kishi. Taxminan {m} daqiqadan keyin kiring."
- Yo'lga chiqish: "15 daqiqa qoldi — yo'lga chiqing."
- Keyin: "Qabul qanday o'tdi?" ⭐1…⭐5 + [Keyingi qabulga yozilish]

- **FR-160 [MVP]** Barcha matnlar `uz`/`ru` lokalizatsiya fayllarida; kodda qattiq yozilgan matn yo'q.
- **FR-161 [MVP]** Bot **faqat API orqali** ishlaydi; to'g'ridan-to'g'ri DB'ga murojaat yo'q.
- **FR-162 [MVP]** Webhook rejimi (prod), polling (dev).

---

## 10. Fon vazifalari (Celery)

| Vazifa | Ishga tushishi | Bosqich |
|--------|----------------|---------|
| `schedule_reminders(appointment_id)` | navbat yaratilganda/ko'chirilganda — 24h (V2: 2h) eslatmani rejalashtiradi | MVP |
| `send_reminder(reminder_id)` | ETA bo'yicha; yuborishdan oldin navbat hali faolligini tekshiradi | MVP |
| `mark_no_shows` | har 5 daqiqa: `booked/confirmed` va `start_at + grace` o'tgan → `no_show` | MVP |
| `update_wait_estimates(doctor_id)` | holat o'zgarganda: navbatdagi bemorlarga FR-084/085 xabarini yangilaydi | MVP |
| `send_feedback_request(appointment_id)` | `completed` dan 30 daq keyin | MVP |
| `offer_freed_slot(slot)` | bekor/no_show'dan keyin — kutish ro'yxatiga taklif | V2 |
| `expire_waitlist_offers` | har daqiqa | V2 |
| `compute_no_show_risk` | har kecha + navbat yaratilganda | AI |
| `retrain_models` | haftalik | AI |
| `daily_stats_snapshot` | har kecha 23:55 | MVP |

- **NFR-001** Vazifalar idempotent bo'lishi SHART (qayta ishga tushsa ikki marta xabar ketmaydi).

---

## 11. AI qatlami

> AI navbatni "ro'yxat"dan **"bashorat qiladigan tizim"**ga aylantiradi.
> **Qoida:** ML'dan boshlamaymiz. Avval oddiy qoida/formula — u ham foyda beradi va ma'lumot yig'adi. Shuning uchun MVP'da ham har bir holat o'zgarishi vaqti saqlanadi.

| # | Funksiya | Kim uchun | Ustuvorlik |
|---|----------|-----------|------------|
| 01 | Kutish vaqti bashorati | Bemor | ⭐ asosiy |
| 02 | Kelmay qolish xavfi | Egasi, registrator | ⭐ asosiy |
| 03 | AI registrator (matn/ovoz, uz/ru) | Bemor, registrator | ⭐ asosiy |
| 04 | Aqlli kutish ro'yxati | Egasi | keyin |
| 05 | Yo'naltirish ("Tishim og'riyapti" → mutaxassis). **Tashxis emas** | Bemor | keyin |
| 06 | Yuklama prognozi | Egasi | keyin |

### 11.1. Kutish vaqti bashorati
- **FR-200 [MVP]** 1-bosqich: §6.6 formulasi (shifokor + xizmat bo'yicha median).
- **FR-201 [AI]** 2-bosqich: ML model (gradient boosting). Belgilar: shifokor, xizmat, kun vaqti, hafta kuni, yangi yoki qayta bemor, oldindagi navbatlar soni, joriy kechikish. Nishon: `completed_at − started_at` va haqiqiy kutish (`started_at − arrived_at`).
- **FR-202 [AI]** Real ma'lumot 4–6 hafta yig'ilgach o'qitiladi. Ishga tushirish sharti: offline baholashda MAE oddiy formulaga nisbatan kamida 15% yaxshi. Natijalar A/B (shifokorlar bo'yicha) solishtiriladi.
- **FR-203** Har check-in va yakunda qayta hisoblanadi; `predicted_wait_min` saqlanadi (keyin aniqlikni o'lchash uchun).

### 11.2. Kelmay qolish xavfi
- **FR-210 [AI]** Belgilar: oldin kelmay qolganmi (`no_show_count`), bron va qabul orasi necha kun, eslatmaga javob berdimi (`reminder_response`), kun va soat, birinchi tashrifmi, manba (bot/registrator).
- **FR-211 [AI]** Model: avval **oddiy qoidalar** (ballar yig'indisi), keyin **logistik regressiya**. Chiqish: xavf 0–100%.
- **FR-212 [AI]** Harakatlar:
  | Xavf | Harakat |
  |------|---------|
  | Past (< 30) | Oddiy 24h eslatma |
  | O'rta (30–60) | + 2 soat oldin qo'shimcha eslatma |
  | Yuqori (> 60) | + registratorga qo'ng'iroq vazifasi (qizil qator) + kutish ro'yxatidan **zaxira bemor** tayyorlash |
- **FR-213** Etika: model bemorni **jazolash uchun ishlatilmaydi** (navbatni rad etish, narx oshirish TAQIQLANADI) — faqat qo'shimcha eslatma va zaxira uchun. Bemorga xavf ballari ko'rsatilmaydi.
- **FR-214** Maqsad — eslatmaning o'zi emas, **bo'sh qoladigan vaqtni oldindan to'ldirish**.

### 11.3. AI registrator (tool calling)
Misol:
> **Bemor:** Tishim 3 kundan beri og'riyapti. Ertaga ishdan keyin bo'sh vaqt bormi?
> **AI:** Sizga stomatolog-terapevt kerak bo'ladi. Ertaga Dr. Aliyevda 18:00 va 18:30 bo'sh. Qaysi biri qulay?
> **Bemor:** 18:30

Ichkarida:
```
find_specialist("tish og'rig'i")                  → stomatolog-terapevt
get_free_slots(xizmat, sana="ertaga", dan="18:00") → 18:00, 18:30
create_appointment("18:30")                        → tasdiq
```
- **FR-220 [AI]** LLM o'zi vaqt "o'ylab topmaydi" — faqat bizning funksiyalarimizni chaqiradi: `find_specialist`, `list_services`, `get_free_slots`, `create_appointment`, `cancel_appointment`, `reschedule_appointment`, `get_my_appointments`, `get_clinic_info`. Javobdagi vaqtlar faqat tool natijasidan olinadi.
- **FR-221 [AI]** `create_appointment` dan oldin bemordan **aniq tasdiq** olinadi (tugma "Tasdiqlash").
- **FR-222 [AI]** Qoidalar (system prompt + kod darajasida tekshiruv):
  - AI **tashxis qo'ymaydi**;
  - shoshilinch belgilarda (ko'krak og'rig'i, nafas qisishi, qattiq qon ketish, hushdan ketish va h.k.) — **"103 ga qo'ng'iroq qiling"** deydi va yozilishni davom ettirmaydi;
  - bo'sh vaqtni faqat bizning API'dan oladi;
  - klinika mavzusidan tashqari savollarga javob bermaydi.
- **FR-223 [AI]** Til: o'zbek (lotin va kirill) va rus. O'zbek tilini tushunish real misollarda sinaladi (kamida 100 ta haqiqiy so'rovdan iborat baholash to'plami).
- **FR-224 [AI]** Ovozli xabar: Telegram voice → STT (nutq → matn) → xuddi shu oqim.
- **FR-225 [AI]** Fallback: AI 2 marta tushunmasa yoki xato bo'lsa → oddiy tugmali menyuga o'tkaziladi.
- **FR-226 [AI]** LLM'ga yuboriladigan matnda telefon, to'liq ism kabi ortiqcha shaxsiy ma'lumotlar bo'lmaydi (ID bilan almashtiriladi).
- **FR-227 [AI]** Har suhbat jurnallanadi (`AIConversation`): tokenlar, tool chaqiruvlari, natija — sifat va xarajat monitoringi uchun.

### 11.4. Aqlli kutish ro'yxati [AI]
- **FR-230** Bo'shagan slotga nomzodlarni tartiblash: vaqt mosligi, bemorning kutish muddati, javob berish ehtimoli, masofa/oldingi xatti-harakat. Birinchi taklif eng yuqori ballga.

### 11.5. Yo'naltirish [AI]
- **FR-240** Bemor shikoyatini mutaxassislikka moslash (`Specialty.keywords` + LLM). Javobda doim: "Bu tashxis emas, aniq xulosani shifokor beradi."

### 11.6. Yuklama prognozi [AI]
- **FR-250** Ertangi kun uchun: kutilayotgan bemorlar soni (bron − kutilgan no-show + kutilgan walk-in), shifokorlar bo'yicha; "nechta shifokor kerak" tavsiyasi.

---

## 12. Xavfsizlik va shaxsiy ma'lumotlar

> **Tibbiy ma'lumot — ishonch masalasi.** Ushbu bo'lim huquqiy maslahat emas. Pilotdan oldin "Shaxsga doir ma'lumotlar to'g'risida"gi qonun talablari va klinika bilan shartnoma mutaxassis bilan aniqlashtirilishi SHART.

- **NFR-010 [MVP] Minimal ma'lumot:** faqat ism, telefon, xizmat. Tashxis va kasallik tarixi saqlanmaydi. `note` maydonida tibbiy ma'lumot yozmaslik haqida ogohlantirish.
- **NFR-011 [MVP] Rollar:** registrator, shifokor va egasi faqat o'ziga kerakli ma'lumotni ko'radi (§3.2). Ruxsatlar har bir API endpoint'da testlanadi.
- **NFR-012 [MVP] Rozilik:** bot boshida ma'lumotlarni qayta ishlashga rozilik so'raladi; rozilik matni versiyasi va vaqti saqlanadi. Bemor "Ma'lumotlarimni o'chirish" so'rovini yubora oladi (anonimlashtirish).
- **NFR-013 [MVP] Server joyi:** O'zbekiston fuqarolarining shaxsiy ma'lumotlari O'zbekistondagi serverda saqlanishi talab qilinadi — **hostingni tanlashdan oldin tekshirish SHART.**
- **NFR-014 [AI]** AI xizmatiga yuboriladigan matnda ortiqcha shaxsiy ma'lumot bo'lmasin (FR-226).
- **NFR-015 [MVP]** HTTPS majburiy; `SECRET_KEY`, tokenlar `.env` da; `DEBUG=False` prod'da; xavfsiz cookie, CSRF, HSTS.
- **NFR-016 [MVP]** Audit jurnali: kim qaysi navbatni yaratdi/o'zgartirdi/bekor qildi (`AppointmentStatusLog` + admin LogEntry).
- **NFR-017 [MVP]** Telegram webhook maxfiy token bilan tekshiriladi; QR tokenlar imzolangan (Django `signing`) va muddatli.
- **NFR-018 [MVP]** Kundalik zaxira nusxa (backup), 30 kun saqlanadi; tiklash oyiga bir marta sinab ko'riladi.
- **NFR-019** Kutish zali ekranida to'liq ism ko'rsatilmaydi (FR-122).

---

## 13. Nofunksional talablar

| ID | Talab |
|----|-------|
| NFR-020 | Slot API javobi ≤ 300 ms (p95), bitta shifokor/kun |
| NFR-021 | Bot javobi ≤ 1 s (AI'siz), AI javobi ≤ 6 s |
| NFR-022 | Registrator ekrani yangilanishi ≤ 10 s (MVP), ≤ 1 s (V2, WebSocket) |
| NFR-023 | Yuklama: 1 klinika — 20 shifokor, 500 navbat/kun; tizim 50 klinikagacha gorizontal kengayadi |
| NFR-024 | Mavjudlik: ish vaqtida 99.5% |
| NFR-025 | Vaqt zonasi: `USE_TZ=True`, `TIME_ZONE="Asia/Tashkent"`; ekranda mahalliy vaqt |
| NFR-026 | Tillar: `uz` (asosiy), `ru`; Django i18n |
| NFR-027 | Brauzer: Chrome/Edge/Safari oxirgi 2 versiya; registrator ekrani 1366×768 dan; shifokor ekrani planshet/telefon |
| NFR-028 | Kod sifati: `ruff`, `black`, type hints; PR orqali review; test qamrovi `appointments` va `clinics` uchun ≥ 85% |
| NFR-029 | Loglar: strukturali (JSON), Sentry xatolar uchun; loglarda telefon raqami maskalangan |
| NFR-030 | Konfiguratsiya: 12-factor, `.env`; `docker-compose up` bilan lokal ishga tushadi |

---

## 14. Testlash talablari

> **Testlarni avval o'zimiz yozamiz — AI kodni ularga moslab yozadi.** Ish tartibi: prompt → tekshir → test → commit, kichik qadamlar bilan.

### 14.1. Slot hisoblash — 5 asosiy test (Sprint 1, majburiy)
| ID | Test | Kutilgan natija |
|----|------|-----------------|
| T-001 | Bo'sh kun | Barcha slotlar chiqadi (09:00–14:00, 30 daq → 10 ta) |
| T-002 | Band slot | Ro'yxatda yo'q |
| T-003 | Tanaffus vaqti | Chiqmaydi |
| T-004 | Oxirgi slot | Jadvaldan oshmaydi (`slot + davomiylik <= tugash`) |
| T-005 | **Ikki bemor bir slotni ololmaydi** | Ikkinchisi 409/`IntegrityError`; parallel (ikki thread, `TransactionTestCase`) sinov |

### 14.2. Qo'shimcha testlar
| ID | Test |
|----|------|
| T-006 | Dam olish kuni / `ScheduleException` — slot yo'q |
| T-007 | Bekor qilingan va `no_show` navbat slotni band qilmaydi |
| T-008 | Turli davomiylikdagi xizmatlar kesishmasi (30 daq navbat ichiga 60 daq xizmat sig'maydi) |
| T-009 | Bugun: `min_booking_notice` dan oldingi slotlar chiqmaydi |
| T-010 | `booking_horizon_days` dan keyin slot yo'q |
| T-011 | "Farqi yo'q" — shifokorlar slotlari birlashadi |
| T-020 | Holat mashinasi: barcha ruxsat etilgan o'tishlar ishlaydi |
| T-021 | Taqiqlangan o'tishlar (masalan, `completed → cancelled`) xato beradi |
| T-022 | Har o'tishda `*_at` va `AppointmentStatusLog` yoziladi |
| T-023 | Shifokorda bir vaqtda ikkita `in_progress` bo'lmaydi |
| T-024 | Ko'chirish atomarligi: yangi slot band bo'lsa, eski navbat o'zgarmaydi |
| T-030 | Walk-in eng yaqin bo'sh oynaga tushadi |
| T-031 | Kutish formulasi: misol `7 + 1 × 18 = 25` |
| T-040 | Rollar: shifokor bemor telefonini ko'rmaydi; boshqa klinika ma'lumoti 404 |
| T-050 | Eslatma bekor qilingan navbatga yuborilmaydi; idempotentlik |
| T-051 | `mark_no_shows` faqat grace o'tganlarni belgilaydi |
| T-060 | Bot oqimi: e2e (aiogram mock) — yozilish, bekor, ko'chirish |
| T-070 [AI] | AI registrator: shoshilinch belgida "103"; tashxis qo'ymaydi; vaqtni faqat tool'dan oladi (baholash to'plami) |

---

## 15. Ishlab chiqish ketma-ketligi (sprintlar)

> 4 ta haftalik sprint, keyin bitta klinikada pilot. **Har sprint oxirida ishlaydigan demo SHART.**
> Jamoa rollari: **Backend** (modellar, API, holatlar) · **Bot** (aiogram, suhbat oqimi) · **Admin panel** (registrator ekrani) · **AI + mijoz** (bashorat, klinika suhbatlari). Har kim butun tizim xaritasini bilishi SHART.

### Sprint 0 — Tayyorgarlik (1–2 kun)
1. Loyiha nomi `ClinicQueue`, Django paketi `clinicqueue` ✅
2. Git repozitoriy, `.gitignore`, `README.md`, `.env.example`.
3. `docker-compose`: PostgreSQL (+`btree_gist`), Redis.
4. Sozlamalar: `django-environ`, `TIME_ZONE`, `LANGUAGE_CODE="uz"`, `LANGUAGES`, `apps/` tuzilmasi.
5. Linter, pre-commit, pytest + pytest-django, CI (GitHub Actions: lint + test).
6. Klinika suhbatlari (uyga vazifa): har jamoa 2 ta klinika bilan (§19.3).

**Qabul mezoni:** `docker-compose up` → `manage.py check` va bo'sh test to'plami yashil.

### Sprint 1 — Yadro (1-hafta)
1. Modellar: `Clinic`, `Specialty`, `Doctor`, `Service`, `WorkSchedule`, `ScheduleException`, `Patient`, `Appointment`, `AppointmentStatusLog`, `StaffProfile`.
2. Cheklovlar: `ExclusionConstraint`, CHECK'lar, indekslar; migratsiyalar.
3. **Avval testlar T-001…T-011**, keyin `get_free_slots`.
4. Holat mashinasi `transition()` + T-020…T-024.
5. `create_appointment()` (BR-020…BR-023) + T-005 parallel testi.
6. Django admin: barcha modellar, filtrlar, qidiruv.
7. Seed buyrug'i: `manage.py seed_demo` (1 klinika, 3 shifokor, 5 xizmat, jadvallar).

> **AI uchun birinchi prompt:** "Django loyihasida clinic ilovasi uchun modellar yoz: Clinic, Doctor, Service, WorkSchedule, Patient, Appointment. Talab: Appointment'da status (band, tasdiqlandi, keldi, qabulda, yakunlandi, bekor, kelmadi) va har o'tish vaqti saqlansin; bir shifokorga bir vaqtda ikki navbat yozilmasin. Cheklov: hozircha API va bot yo'q, faqat modellar, admin va migratsiyalar."

**Demo:** admin'da navbat yaratish; ikkinchi kesishuvchi navbat rad etiladi; 5 slot testi yashil.

### Sprint 2 — API va Telegram bot (2-hafta)
1. DRF: §8 dagi MVP endpointlar, ruxsatlar, OpenAPI.
2. Bot: `/start`, til, rozilik, kontakt (FR-050…053).
3. Yozilish oqimi FR-060…069.
4. Mening navbatlarim, bekor qilish, ko'chirish FR-070…073.
5. Tasdiq xabari + xarita; QR kod navbat kartasida.
6. Testlar T-040, T-060.

**Demo:** telefonda botdan 1 daqiqada yozilish, bekor qilish, ko'chirish; registrator admin'da ko'radi.

### Sprint 3 — Jonli navbat va eslatmalar (3-hafta)
1. Celery + Beat; `schedule_reminders`, `send_reminder` (24h, 3 tugma), `mark_no_shows`, `send_feedback_request`.
2. Registrator ekrani FR-100…109 (HTMX, 10 s polling).
3. Check-in: tugma + QR skaner FR-090…092.
4. Walk-in qo'shish (§6.4).
5. Shifokor ekrani FR-110…114.
6. Kunlik statistika FR-140.
7. Testlar T-030, T-050, T-051.

**Demo:** to'liq kun simulyatsiyasi — bron, eslatma, "Kelaman", check-in, qabul, yakun, baho; walk-in; kelmagan bemor avtomatik `no_show`.

### Sprint 4 — AI (4-hafta)
1. Kutish vaqti formulasi (§6.6, FR-200) + bot xabarlari FR-084/085 + T-031.
2. No-show xavfining **qoidaga asoslangan** versiyasi (FR-211) + registrator ekranida qizil qator (FR-108).
3. AI registrator prototipi (FR-220…227): tool calling, uz/ru matn, xavfsizlik qoidalari, T-070.
4. Baholash to'plami: 100 ta real so'rov (klinika suhbatlaridan).

**Demo:** botga erkin matn yozib yozilish; bemorga "Sizdan oldin 2 kishi, ~25 daqiqa"; xavfli navbat qizil.

### Sprint 5 — Pilot (2 hafta)
§16 ga qarang.

### Keyingi bosqichlar (pilotdan keyin) — tartib bilan
1. **V2-1:** 2 soat oldin eslatma + xarita (FR-083).
2. **V2-2:** Kutish ro'yxati va bo'shagan slot taklifi (FR-130…132).
3. **V2-3:** Kutish zali ekrani + WebSocket (FR-120…123, FR-105 V2).
4. **V2-4:** Shifokor yuklamasi va davr statistikasi (FR-141…143).
5. **AI-1:** No-show logistik regressiya (FR-211), ML kutish modeli (FR-201) — 4–6 hafta ma'lumotdan keyin.
6. **AI-2:** Ovozli yozilish (FR-224), aqlli kutish ro'yxati (FR-230), yo'naltirish (FR-240).
7. **AI-3:** Yuklama prognozi (FR-250).
8. **V3:** sayt va sharhlar, onlayn to'lov (Click/Payme), ko'p filialli klinikalar, har klinikaga alohida bot.

---

## 16. Pilot

- **Doira:** 1 klinika (tanish stomatologiya — eng yaxshi boshlanish), 2 hafta, real bemorlar.
- **Tayyorgarlik:** shartnoma va ma'lumotlar bo'yicha kelishuv (§12), O'zbekistondagi hosting, xodimlarni 1 soatlik o'qitish, klinikada bot QR posteri.
- **Pilotdan oldin o'lchov (baseline):** 1 hafta — no-show %, kuniga qo'ng'iroqlar soni, o'rtacha kutish (qo'lda).
- **Pilot davomida:** kundalik 10 daqiqalik qo'ng'iroq registrator bilan; xatolar Sentry'da; har kuni KPI (§1.4).
- **Yakuniy hisobot:** KPI oldin/keyin; registrator, shifokor, egasi, 10 ta bemor bilan suhbat; keyingi bosqich ustuvorliklari qayta ko'rib chiqiladi.
- **Chiqish mezoni:** kritik xato 0 ta (ikki marta band qilingan slot, yo'qolgan navbat, noto'g'ri bemorga xabar); bemorlarning ≥ 30% bot orqali yozilgan.

---

## 17. Keyingi bosqichlar

| Qism | MVP · 1–4 hafta | 2-versiya | AI qatlami |
|------|-----------------|-----------|------------|
| Yozilish | Bot: xizmat → shifokor → vaqt | Sayt va sharh | Matn yoki ovoz bilan yozilish |
| Eslatma | 24 soat oldin, 3 tugma | 2 soat oldin + xarita | Xavfli bemorga qo'shimcha eslatma |
| Bo'shagan slot | Bekor qilinsa, yana bo'sh | Kutish ro'yxatiga avtomatik taklif | Kimga birinchi taklif qilishni tanlash |
| Navbat holati | Admin panelda jonli ro'yxat | Kutish zali ekrani | Kutish vaqtini bashorat |
| Statistika | Kunlik qabullar soni | Shifokor yuklamasi | Ertangi yuklama prognozi |

Kelajak g'oyalari: Click/Payme orqali oldindan to'lov; mobil ilova; DMED/katalog integratsiyasi; AI telefon yordamchisi (Doctolib misolidagi kabi qo'ng'iroqlarga 24/7 javob).

---

## 18. Xavflar va ochiq savollar

| # | Xavf / savol | Yumshatish |
|---|--------------|------------|
| 1 | Klinikalar "kelmay qolish muammo emas" desa | AI no-show qismini qayta ko'rib chiqish; suhbat natijalariga qarab ustuvorlikni o'zgartirish |
| 2 | LLM o'zbek tilini yetarli tushunmasligi | Baholash to'plami; fallback tugmali menyu; rus tili |
| 3 | Shaxsiy ma'lumotlar qonunchiligi, server joyi | Huquqshunos bilan maslahat; mahalliy hosting |
| 4 | Registrator yangi tizimga o'tishni istamasligi | Bitta ekran, minimal bosish, o'qitish, qog'oz bilan parallel 1 hafta |
| 5 | Telegram'siz bemorlar | Registrator orqali yozish va walk-in to'liq qo'llab-quvvatlanadi |
| 6 | Race condition | DB cheklovi + qulf + parallel test (T-005) |
| 7 | ML uchun ma'lumot yetishmasligi | Avval formula/qoidalar; holat vaqtlarini MVP'dan yig'ish |

**Ochiq savollar (klinika suhbatlaridan keyin yopiladi):**
1. Slot qadami: xizmat davomiyligi yoki qat'iy 15 daqiqa?
2. Bitta navbatda bir nechta xizmat kerakmi?
3. Kutish zali ekranida ism yoki faqat raqam?
4. Bir bemorga necha marta no-show'dan keyin registrator tasdig'i kerak (agar umuman kerak bo'lsa — FR-213 doirasida)?
5. Klinika hozir qaysi dasturdan foydalanadi va undan import kerakmi?

---

## 19. Ilovalar

### 19.1. Muhit o'zgaruvchilari (`.env.example`)
```
DJANGO_SECRET_KEY=
DJANGO_DEBUG=False
DJANGO_ALLOWED_HOSTS=
DATABASE_URL=postgres://clinicqueue:***@db:5432/clinicqueue
REDIS_URL=redis://redis:6379/0
TELEGRAM_BOT_TOKEN=
TELEGRAM_WEBHOOK_SECRET=
BOT_SERVICE_TOKEN=
LLM_API_KEY=
STT_API_KEY=
SENTRY_DSN=
```

### 19.2. Definition of Done (har bir vazifa uchun)
- [ ] Talab ID'si PR tavsifida ko'rsatilgan
- [ ] Testlar yozilgan va yashil; qamrov pasaymagan
- [ ] Ruxsatlar tekshirilgan (rol bo'yicha)
- [ ] uz/ru matnlar lokalizatsiyada
- [ ] Migratsiyalar qo'shilgan va orqaga qaytarish mumkin
- [ ] OpenAPI yangilangan (API o'zgargan bo'lsa)
- [ ] Code review o'tgan; demo'da ko'rsatish mumkin

### 19.3. Klinika suhbatlari uchun savollar (Mom Test)
> G'oyamizni maqtatish emas, ularning hozirgi hayotini so'raymiz. Har suhbatdan 3 ta asosiy gapni yozib keling.

- **Registratorga:** Bemorlar hozir qanday yoziladi? Kuniga nechta qo'ng'iroq bo'ladi? Oxirgi marta navbat qanday chalkashib ketgan?
- **Klinika egasiga:** Kuniga nechta bemor kelmay qoladi? Bo'sh qolgan vaqt qancha pulga tushadi? Hozir qaysi dasturdan foydalanasiz va nimasi yoqmaydi?
- **Bemorga:** Oxirgi marta qanday yozildingiz? Qancha kutdingiz? Telegram bot orqali yozilarmidingiz?

### 19.4. Bozor tahlili
| Yechim | Turi | Nima qiladi |
|--------|------|-------------|
| DMED (Uzinfocom) | Katalog + ilova | Shifokor va klinikaga onlayn yozilish, narxlar |
| ZorDoc | Katalog + ilova | Shifokor va klinikaga onlayn yozilish |
| Med24 | Katalog | Klinika va shifokor sharhlari, Telegram orqali yozib qo'yadi |
| MEDPAY | Klinika servisi | To'lov, yozilish va elektron hujjatlar |
| Doctolib (Yevropa) | Klinika dasturi + AI | AI telefon yordamchisi, eslatmalar, kelmay qolish statistikasi |

Xulosa: O'zbekistonda katalog turidagi yechimlar bor. ClinicQueue imkoniyati — klinikaning ichida, kun davomida: jonli navbat, navbatsiz kelganlar, kutish vaqti va bo'sh qolgan slotlar.
