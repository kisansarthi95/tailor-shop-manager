# Tailor Shop Manager – દરજી એપ ✂️

**Free mobile app for tailors (darji) – customer measurements, orders with tag numbers, fabric photos, karigar work tracking, cash/UPI payments with QR, and WhatsApp order cards. Gujarati interface, works in the browser, no install needed.**

### ▶️ એપ ખોલો: **https://kisansarthi95.github.io/tailor-shop-manager/**

![Tailor Shop Manager](og.png)

---

## ગુજરાતીમાં

દરજીની દુકાન માટે મફત એપ. ફોનના બ્રાઉઝરમાં લિંક ખોલો એટલે ચાલુ. કોઈ લૉગિન નહીં, કોઈ ચાર્જ નહીં.

**શું શું થાય છે?**
- **ગ્રાહક અને માપ** – પુરુષ, સ્ત્રી, બાળકોનાં કપડાં. માપ લખતી વખતે શરીરનું ચિત્ર દેખાય.
- **નવો ઓર્ડર 6 પગલાંમાં** – ગ્રાહક → કોના માટે → કપડાં → માપ → કાપડના ફોટા → ભાવ અને તારીખ.
- **ટેગ નંબર** – દરેક જોડને આપમેળે નંબર (જેમ કે 211226-01/1), કાપડ પર લગાવવા.
- **કામગીરી** – દરેક જોડ કયા સ્ટેજમાં છે: કટિંગ, સિલાઈ, ફિનિશિંગ, ટ્રાયલ, તૈયાર. એક બટનથી આગળ.
- **કારીગર** – કોને કયું કામ આપ્યું અને કેટલી મજૂરી બાકી.
- **પૈસા** – રોકડ / UPI / કાર્ડ, ભેગું પણ. ઓછા આપે તો ઉધાર બાકી, વધારે આપે તો બીજા બાકીમાં જમા.
- **UPI QR** – દુકાનના નામ અને રકમ સાથેનું QR કાર્ડ, સ્કેન કરો કે WhatsApp માં મોકલો.
- **WhatsApp** – ઓર્ડર મળ્યાનું કાર્ડ, "કપડાં તૈયાર છે" નો મેસેજ, બાકી રકમની યાદ.
- **AI ડિઝાઇન સ્ટુડિયો** – ChatGPT માટે તૈયાર prompt. તમારા પોતાના ChatGPT થી ડિઝાઇનનો ફોટો બનાવો (એપમાં કોઈ AI ચાર્જ નથી).
- **ઇન્ટરનેટ વગર પણ ચાલે** અને હોમ સ્ક્રીન પર ઉમેરી શકાય.

**ફોનમાં એપની જેમ રાખવા:** Chrome માં લિંક ખોલો → ઉપર ⋮ → **"Add to Home screen" / "Install app"**.

> ⚠️ **બેકઅપ ખૂબ જરૂરી:** બધો ડેટા ફક્ત તમારા ફોનમાં જ રહે છે (કોઈ સર્વર પર નહીં). સેટિંગ્સ → **"બેકઅપ લો"** દબાવી ફાઇલ WhatsApp / Google Drive માં સાચવો. નવા ફોનમાં **"પાછું લાવો"** થી બધું પાછું આવે.
>
> શરૂઆતમાં 10 નમૂનાના ગ્રાહક હોય છે – સમજાઈ જાય પછી ડિલીટ કરી દો.

---

## English

A free, offline-first web app for small tailoring shops, built for Gujarati-speaking tailors and simple enough for anyone to use by looking at the pictures.

**Features**
- Customers with men's / women's / kids' measurements, custom fields, mandatory fields, body diagram hints
- 6-step order wizard, garment pictograms, combos (sets) and alterations
- Auto tag numbers per pair, delivery date per order or per pair
- Work board: every pair by stage (order taken → cutting → stitching → finishing → trial → ready) with one-tap "next"
- Karigar (worker) assignment and labour tracking
- Payments per pair: cash / UPI / card / mixed, part payments, credit (udhar), part delivery, payment history
- Branded UPI QR payment card, WhatsApp order card and "ready" messages
- AI Design Studio: generates a ChatGPT prompt — no AI API, no keys, no cost inside the app
- Works offline (PWA), installable on the home screen
- Data stays on the device (IndexedDB); JSON backup and restore in Settings

**Tech:** single `index.html` (vanilla JS, no build step), `sw.js` for offline, `manifest.webmanifest` for install. Hosted on GitHub Pages.

## Screenshots

| Dashboard | Orders | Customer | Work board | Payment |
|---|---|---|---|---|
| ![](screenshots/1-dashboard.png) | ![](screenshots/2-orders.png) | ![](screenshots/3-customer.png) | ![](screenshots/4-work.png) | ![](screenshots/5-payment.png) |

## License

Free to use for any tailor shop.
