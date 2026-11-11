# XauScalper — dizayn hujjati

Sana: 2026-11-11

## Maqsad

MetaTrader 5 uchun to'liq avtomatik savdo qiluvchi Expert Advisor. Exness
brokerida, oltinda (XAUUSD), M5 grafikda, Standard Cent hisobda, 100 $ gacha
depozit bilan ishlaydi.

Muvaffaqiyat mezoni: bot MetaEditor'da xatosiz kompilyatsiya bo'ladi, Strategy
Tester'da 1–2 yillik tarixda ishlaydi, har bir bitimi quyidagi qoidalarga mos
keladi va hech qachon belgilangan risk chegaralaridan chiqmaydi. Foyda
kafolatlanmaydi; foydalilik backtest va demo sinovda aniqlanadi.

## Doiradan tashqarida

- Martingeyl, grid, zararda lot oshirish, zararli bitimga qo'shimcha kirish.
- Bir vaqtda bir nechta bitim yoki bir nechta instrument.
- Telegram xabarlari, boshqaruv paneli, parametrlarni avtomatik optimallashtirish.

## Fayllar

Hammasi `MQL5/Experts/XauScalper/` papkasida:

| Fayl | Vazifasi |
|---|---|
| `XauScalper.mq5` | Sozlamalar, `OnInit` / `OnTick`, modullarni bog'lash |
| `Signal.mqh` | Indikatorlarni o'qish, buy / sell / yo'q signalini qaytarish |
| `Risk.mqh` | Lot hisobi, kunlik chegaralar hisobi |
| `Filters.mqh` | Vaqt, spred, yangilik filtrlari |
| `TradeManager.mqh` | Bitim ochish, zararsizlik, trailing, majburiy yopish |
| `README.md` | O'rnatish, kompilyatsiya, backtest yo'riqnomasi |

Bot grafikka ulangan instrumentda ishlaydi (Cent hisobda nomi `XAUUSDc`),
instrument nomi kodga qattiq yozilmaydi. O'z bitimlarini magic raqami bilan
ajratadi.

## Signal

Hisob-kitob faqat yangi M5 sham ochilganda, yopilgan shamlar bo'yicha bajariladi.

Sotib olish uchun uchala shart bajarilishi kerak:

1. **Trend.** H1'da EMA(50) > EMA(200) va oxirgi yopilgan H1 sham EMA(50)'dan
   yuqorida yopilgan.
2. **Qaytish.** M5'da oxirgi 5 ta yopilgan shamdan kamida bittasining eng past
   nuqtasi EMA(20)'ga teng yoki undan past.
3. **Impuls.** Oxirgi yopilgan M5 sham o'suvchi (yopilish > ochilish), undan
   oldingi shamning eng yuqori nuqtasidan tepada yopilgan, RSI(14) > 50.

Sotish — ko'zguli teskarisi (EMA(50) < EMA(200), eng yuqori nuqta EMA(20)'ga
tekkan, pasayuvchi sham oldingi shamning eng past nuqtasidan pastda yopilgan,
RSI < 50).

Kirish: signal chiqqan shamdan keyingi sham ochilishida bozor narxida.

## Stop, maqsad, lot

- **Stop-loss (buy):** oxirgi 5 ta M5 shamning eng past nuqtasi − 0.5 × ATR(14).
  Sell uchun: eng yuqori nuqta + 0.5 × ATR(14).
- **Take-profit:** stop masofasi × 1.5.
- **Bitim ochilmaydi, agar:**
  - stop masofasi < 3 × joriy spred;
  - stop masofasi > 3 × ATR(14);
  - stop masofasi brokerning minimal stop darajasidan (`SYMBOL_TRADE_STOPS_LEVEL`) kichik.
- **Lot:** `balans × risk% ÷ (stop masofasi × bir punkt qiymati)`, lot qadamiga
  pastga yaxlitlanadi. Natija minimal lotdan kichik bo'lsa bitim ochilmaydi;
  maksimal lotdan katta bo'lsa maksimal lot olinadi.

## Filtrlar

Barcha vaqtlar broker serveri vaqti bo'yicha (Exness MT5'da UTC+0).

- **Sessiya:** yangi bitim faqat 07:00–20:00 oralig'ida.
- **Juma:** 18:00 dan keyin yangi bitim yo'q; 20:00 da ochiq bitim yopiladi.
- **Spred:** joriy spred `MaxSpreadPoints` dan katta bo'lsa kirish yo'q.
- **Yangiliklar:** MT5 iqtisodiy taqvimidagi USD bo'yicha yuqori ahamiyatli
  voqeadan 15 daqiqa oldin va 15 daqiqa keyin kirish yo'q. Taqvim Strategy
  Tester'da mavjud emas, shuning uchun testda bu filtr avtomatik o'chadi.

Filtrlar faqat yangi kirishni to'sadi; ochiq bitim boshqaruvi davom etadi.

## Bitimni boshqarish

- **Bitta bitim.** Botning ochiq bitimi bor paytda yangi signal e'tiborga olinmaydi.
- **Zararsizlik.** Foyda dastlabki stop masofasiga (1R) yetganda stop kirish
  narxi + joriy spredga ko'chiriladi.
- **Trailing.** Zararsizlikdan keyin har yangi M5 shamda stop oxirgi yopilish
  narxidan 1.5 × ATR(14) masofaga suriladi. Stop faqat foyda tomonga siljiydi.

## Kunlik himoya

Kun server vaqti bo'yicha 00:00 da yangilanadi. Quyidagilardan biri bajarilsa,
kun oxirigacha yangi bitim ochilmaydi:

- kun boshidagi balansga nisbatan zarar (ochiq bitim bilan birga) ≥ 3%;
- ketma-ket 3 ta zararli bitim;
- shu kuni 8 ta bitim ochilgan.

Kunlik zarar chegarasiga ochiq bitim bilan yetilsa, o'sha bitim darhol yopiladi.

## Sozlamalar (standart qiymatlar)

| Parametr | Qiymat |
|---|---|
| `RiskPercent` | 1.0 |
| `TrendFastEMA` / `TrendSlowEMA` (H1) | 50 / 200 |
| `PullbackEMA` (M5) | 20 |
| `PullbackLookback` | 5 |
| `RSIPeriod` | 14 |
| `ATRPeriod` | 14 |
| `SLBufferATR` | 0.5 |
| `RewardRatio` | 1.5 |
| `MinSLSpreadMult` | 3.0 |
| `MaxSLATRMult` | 3.0 |
| `TrailATRMult` | 1.5 |
| `MaxSpreadPoints` | 300 |
| `SessionStartHour` / `SessionEndHour` | 7 / 20 |
| `FridayStopHour` / `FridayCloseHour` | 18 / 20 |
| `UseNewsFilter` / `NewsMinutes` | true / 15 |
| `DailyLossPercent` | 3.0 |
| `MaxConsecLosses` | 3 |
| `MaxTradesPerDay` | 8 |
| `MagicNumber` | 20261111 |

`MaxSpreadPoints` Exness Standard Cent hisobidagi haqiqiy oltin sprediga qarab
birinchi sinovda tekshiriladi va kerak bo'lsa o'zgartiriladi.

## Xatolarni qayta ishlash

- Indikator ma'lumoti hali tayyor bo'lmasa, o'sha tikda hech narsa qilinmaydi.
- Buyurtma to'ldirish rejimi (`FOK` / `IOC`) instrument sozlamasidan aniqlanadi.
- Rekvot yoki narx o'zgarishi xatosida buyurtma 3 martagacha qayta yuboriladi;
  boshqa xatolarda bitim tashlab yuboriladi va sababi jurnalga yoziladi.
- Stop o'zgartirishda brokerning stop va freeze darajalari tekshiriladi.
- Har bir rad etilgan signal sababi (spred, vaqt, yangilik, lot, chegara)
  "Experts" jurnaliga yoziladi.
- Bot qayta ishga tushsa, kunlik hisoblagichlar bitimlar tarixidan tiklanadi.

## Sinov

Ishlab chiqish muhitida MetaTrader yo'q, shuning uchun kompilyatsiya va backtest
foydalanuvchi tomonida bajariladi:

1. MetaEditor'da kompilyatsiya — 0 xato, 0 ogohlantirish.
2. Strategy Tester: XAUUSD, M5, "Every tick based on real ticks", 1–2 yil.
   Tekshiriladi: har bir bitimda stop bor, bir vaqtda bittadan ortiq bitim yo'q,
   sessiyadan tashqarida kirish yo'q, kunlik chegaralar ishlaydi.
3. Demo hisobda kamida 2–4 hafta.
4. Shundan keyin real Standard Cent hisob.
