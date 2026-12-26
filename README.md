# Biznes-qoidalarini-CHECK-UNIQUE-va-DEFAULT-bilan-majburlash
Quyida biznes qoidalari ma'lumotlar bazasi darajasida `NOT NULL`, `DEFAULT`, `UNIQUE` va `CHECK` cheklovlari bilan qat'iy majburlanadigan mehmonxona bron qilish sxemasi (`xonalar` va `bronlar`), `NULL` tuzoqlari hamda tekshiruv `INSERT` misollari keltirilgan.

---

### 1. Sxema: `xonalar` va `bronlar` jadvallari (`CHECK`, `UNIQUE`, `DEFAULT`, `NOT NULL`)

```sql
-- ============================================================================
-- NEGA MA'LUMOTLAR BAZASI CHEKLOVI ILOVA VALIDATSIYASIDAN KUCHLIROQ KAFOLAT?
-- ============================================================================
-- Ilova (backend/frontend) darajasidagi validatsiya faqat o'sha ilova kodi
-- orqali o'tgan so'rovlarni tekshiradi. Lekin real tizimlarda ma'lumotlarga
-- boshqa yo'llar bilan ham murojaat qilinadi:
--   1. ETL / skriptlar / import vazifalari (ayniqsa eski yoki shoshilinch yozilgan);
--   2. Ma'lumotlar bazasi migratsiyalari yoki ma'muriy tuzatishlar;
--   3. Qo'lda yozilgan SQL UPDATE / INSERT so'rovlari (masalan, admin konsolida);
--   4. Yangi mikroservislar yoki ilovadagi xatolar / chetlab o'tilgan endpointlar.
-- Ma'lumotlar bazasidagi cheklovlar esa (CONSTRAINT) barcha ulanishlar va
-- sessiyalar uchun markazlashgan, oxirgi va majburiy himoya qatlami bo'lib
-- xizmat qiladi: buzilgan qoidalar bazaga umuman kirmaydi.
-- ============================================================================

-- ============================================================================
-- IKITA KLASSIK NULL TUZOG'I HAQIDA QAYD:
--   1. UNIQUE va NULL: Standart SQL (va odatda UNIQUE) bo'yicha NULL "noma'lum
--      qiymat" hisoblanadi, boshqa NULL ga teng emas. Shuning uchun oddiy UNIQUE
--      ustunga bir nechta NULL qiymat kiritishga ruxsat beriladi.
--      PostgreSQL 15+ da buni qat'iy bir xil qilish (ya'ni faqat bitta NULL ga
--      ruxsat berish) uchun `UNIQUE NULLS NOT DISTINCT` ishlatiladi.
--   2. CHECK va NULL: Agar CHECK sharti natijasi UNKNOWN (ya'ni NULL orqali
--      hisoblanganda TRUE ham, FALSE ham bo'lmasa) chiqsa, CHECK cheklovi
--      uni buzilgan deb hisoblamaydi (o'tkazib yuboradi). Shu sababli
--      `CHECK (chiqish_sana > kirish_sana)` ni `NOT NULL` ustunlar bilan
--      birga ishlatish yoki kerak bo'lsa `IS NOT NULL` bilan mustahkamlash muhim.
-- ============================================================================

CREATE TABLE xonalar (
    id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    xona_raqami     VARCHAR(20) NOT NULL UNIQUE,
    sigim           INT NOT NULL CHECK (sigim BETWEEN 1 AND 10),
    tunlik_narx     NUMERIC(12, 2) NOT NULL CHECK (tunlik_narx > 0),
    -- Masalan, mehmonning sodiqlik/promo kodi ixtiyoriy bo'lsin:
    -- PostgreSQL 15+ da UNIQUE NULLS NOT DISTINCT qo'llansa, promo_kodi
    -- uchun faqat bitta NULL qiymatga ruxsat beriladi (oddiy UNIQUE esa
    -- bir nechta NULL ga ruxsat beradi).
    promo_kodi      VARCHAR(30) UNIQUE NULLS NOT DISTINCT
);

CREATE TABLE bronlar (
    id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    xona_id         BIGINT NOT NULL REFERENCES xonalar(id) ON DELETE RESTRICT,
    mehmon_ismi     VARCHAR(120) NOT NULL,
    kirish_sana     DATE NOT NULL,
    chiqish_sana    DATE NOT NULL,
    mehmon_soni     INT NOT NULL CHECK (mehmon_soni > 0),
    holat           VARCHAR(20) NOT NULL DEFAULT 'yangi'
                    CHECK (holat IN ('yangi', 'tasdiqlangan', 'bekor_qilingan', 'yakunlangan')),

    -- Mantiqiy sana qoidasi: chiqish sanasi kirish sanasidan keyin bo'lishi shart
    CONSTRAINT chk_chiqish_kirish_sana CHECK (chiqish_sana > kirish_sana),

    -- Bir xonaga bir xil kirish sanasida ikki marta bron tushishini
    -- cheklash uchun kompozit UNIQUE (xona_id, kirish_sana)
    CONSTRAINT uq_xona_kirish_sana UNIQUE (xona_id, kirish_sana)
);

```

---

### 2. `DEFAULT` xatti-harakati: ustun tushirib qoldirilganda vs aniq `NULL` berilganda

```sql
-- Avval bitta to'g'ri xona qo'shamiz
INSERT INTO xonalar (xona_raqami, sigim, tunlik_narx, promo_kodi)
VALUES ('101', 2, 750000.00, 'VIP10');

-- 1) DEFAULT ISHLAYDI: `holat` ustuni INSERT ro'yxatida tushirib qoldirilgan.
-- Natija: `holat` avtomatik 'yangi' bo'ladi.
INSERT INTO bronlar (xona_id, mehmon_ismi, kirish_sana, chiqish_sana, mehmon_soni)
VALUES (1, 'Aziza Karimova', '2026-12-28', '2026-12-30', 2);

-- 2) DEFAULT QO'LLANILMAYDI (XATO BERADI): `holat` ustuniga aniq NULL berilgan.
-- `holat` ustuni `NOT NULL` bo'lgani uchun NULL qiymat DEFAULT ga o'tkazilmaydi
-- va darhol NOT NULL xatosi qaytaradi!
INSERT INTO bronlar (xona_id, mehmon_ismi, kirish_sana, chiqish_sana, mehmon_soni, holat)
VALUES (1, 'Bekzod Rustamov', '2027-01-02', '2027-01-05', 1, NULL);

```

---

### 3. Har bir cheklov tomonidan rad etiladigan `INSERT` misollari

Quyidagi barcha `INSERT` operatorlari ma'lumotlar bazasi cheklovlari sababli **rad etiladi (xato qaytaradi)**:

```sql
-- A) `xonalar.xona_raqami` UNIQUE cheklovi rad etadi ('101' allaqachon bor):
INSERT INTO xonalar (xona_raqami, sigim, tunlik_narx, promo_kodi)
VALUES ('101', 3, 900000.00, 'NEW20');

-- B) `xonalar.tunlik_narx` CHECK (tunlik_narx > 0) rad etadi (narx 0 yoki manfiy bo'la olmaydi):
INSERT INTO xonalar (xona_raqami, sigim, tunlik_narx, promo_kodi)
VALUES ('102', 2, -50000.00, 'ZERO1');

-- C) `xonalar.sigim` CHECK (sigim BETWEEN 1 AND 10) rad etadi (sig'im 0):
INSERT INTO xonalar (xona_raqami, sigim, tunlik_narx, promo_kodi)
VALUES ('103', 0, 600000.00, 'CAP0');

-- D) `xonalar.promo_kodi` UNIQUE NULLS NOT DISTINCT rad etadi (ikkinchi NULL kiritilmoqda):
INSERT INTO xonalar (xona_raqami, sigim, tunlik_narx, promo_kodi)
VALUES ('104', 2, 800000.00, NULL); -- Birinchi NULL (104-xona)
INSERT INTO xonalar (xona_raqami, sigim, tunlik_narx, promo_kodi)
VALUES ('105', 2, 800000.00, NULL); -- Ikkinchi NULL -> PostgreSQL 15+ da xato!

-- E) `bronlar.mehmon_ismi` NOT NULL cheklovi rad etadi:
INSERT INTO bronlar (xona_id, mehmon_ismi, kirish_sana, chiqish_sana, mehmon_soni)
VALUES (1, NULL, '2027-01-10', '2027-01-12', 1);

-- F) `bronlar` CHECK (chiqish_sana > kirish_sana) rad etadi (chiqish sanasi kirishdan oldin):
INSERT INTO bronlar (xona_id, mehmon_ismi, kirish_sana, chiqish_sana, mehmon_soni)
VALUES (1, 'Madina Tosheva', '2027-01-15', '2027-01-12', 2);

-- G) `bronlar.mehmon_soni` CHECK (mehmon_soni > 0) rad etadi:
INSERT INTO bronlar (xona_id, mehmon_ismi, kirish_sana, chiqish_sana, mehmon_soni)
VALUES (1, 'Sardor Aliyev', '2027-01-15', '2027-01-18', 0);

-- H) `bronlar.holat` CHECK (...) rad etadi ('noma'lum_holat' ruxsat etilmagan):
INSERT INTO bronlar (xona_id, mehmon_ismi, kirish_sana, chiqish_sana, mehmon_soni, holat)
VALUES (1, 'Nilufar Qodirova', '2027-01-20', '2027-01-22', 2, 'noma''lum_holat');

-- I) `bronlar` kompozit UNIQUE (xona_id, kirish_sana) rad etadi ('2026-12-28' da 1-xona band):
INSERT INTO bronlar (xona_id, mehmon_ismi, kirish_sana, chiqish_sana, mehmon_soni)
VALUES (1, 'Jasur Tursunov', '2026-12-28', '2026-12-29', 1);

```
