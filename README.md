# KMJ MODZ — FINAL PACK

**Ye hi naya pack hai — baaki sab purane delete ho chuke hain.**

Naya system:
- **Builder style** — MainActivity me bas registers ke niche EK block paste karo, app start
- **FORCE UPDATE** — panel se update bhejo (default ON) → user ki app me cancel button NAHI, app tab tak band jab tak naya update install na ho

```
KMJ-FINAL-PACK/
├── bot.js                     ← PURA PANEL (single file, zero dependency)
├── package.json               ← npm start ke liye
├── KMJ-TIPS.dex               ← Android library (APK ke root me dalne wali)
├── smali/com/kmjtips/core/    ← Smali source (29 files)
├── JAVA/com/kmjtips/core/     ← Java source (7 files, Android Studio wale)
├── PASTE-BLOCK.txt            ← onCreate paste block (SABSE PEHLE YE KHOLO)
├── MainActivity-Example.java  ← Java example
└── GUIDE.md                   ← Full guide (integration + force update)
```

---

## 1) PANEL CHALAO (30 second)

```bash
node bot.js
```

- Browser: **http://localhost:3000**
- **Password: `zyrox2027`** (sirf password, username nahi)
- Data `kmj-data.json` me save hoti hai
- Alag port: `PORT=8080 node bot.js`
- Deploy (Render/VPS): start command `node bot.js`

Panel me:
- **Keys** → card keys banao (1/7/30 din, Lifetime), block/unbind
- **Updates** → version publish (Force checkbox **default ON**)
- **Announcement** → app ke andar live message
- **Devices** → kaunse device ne key li — pura log

---

## 2) APP ME INTEGRATION (smali — APK Editor / MT Manager)

### STEP 1 — DEX
`KMJ-TIPS.dex` → APK ke **ROOT me** (classes.dex ke bagal me)

### STEP 2 — PASTE BLOCK
`MainActivity.smali` kholo → `.locals` line ke **niche** ye block paste karo
(pura block `PASTE-BLOCK.txt` me hai, sirf URL apna dalna):

```smali
# ========== KMJ TIPS - PASTE START ==========
new-instance v0, Lcom/kmjtips/core/KMJConfig$Builder;

invoke-direct {v0}, Lcom/kmjtips/core/KMJConfig$Builder;-><init>()V

const-string v1, "https://your-panel.onrender.com"

invoke-virtual {v0, v1}, Lcom/kmjtips/core/KMJConfig$Builder;->baseUrl(Ljava/lang/String;)Lcom/kmjtips/core/KMJConfig$Builder;

move-result-object v0

invoke-virtual {v0}, Lcom/kmjtips/core/KMJConfig$Builder;->build()Lcom/kmjtips/core/KMJConfig;

move-result-object v0

invoke-static {p0, v0}, Lcom/kmjtips/core/KMJ;->start(Landroid/app/Activity;Lcom/kmjtips/core/KMJConfig;)V
# ========== KMJ TIPS - PASTE END ==========
```

- `.locals 2` se kam hai to badha do
- URL me end ka `/` mat lagana

### STEP 3 — startApp()V
MainActivity.smali ke **last me** naya method, aur **original onCreate ka SARA
code isi me daalo**:

```smali
.method public startApp()V
    .locals 4

    # == YAHAN APNA ORIGINAL onCreate KA CODE ==

    return-void
.end method
```

### STEP 4 — Manifest + Sign
```xml
<uses-permission android:name="android.permission.INTERNET"/>
```
HTTP URL hai to `<application>` me `android:usesCleartextTraffic="true"`

Save → Sign → Install → **Done!**

---

## 3) JAVA WALE (Android Studio)

`JAVA/com/kmjtips/core/` ke 7 files → `app/src/main/java/com/kmjtips/core/`

```java
KMJConfig cfg = new KMJConfig.Builder()
        .baseUrl("https://your-panel.onrender.com")
        .build();

KMJ.start(this, cfg);
```

Original onCreate ka code `private void startApp() { ... }` me shift karo.

---

## 4) FORCE UPDATE KAISE KAAM KARTA HAI

Panel ke **Updates** tab me **Force checkbox ON (default ON)** rakh ke publish karo:

- App me red **"Update Required"** lock dialog — sirf **UPDATE NOW** button
- **Cancel/Later button NAHI, Back button bhi band**
- UPDATE NOW → browser me download → dialog band NAHI hota
- Wapas aao / rotate karo / app dobara kholo → dialog **khud wapas** aata hai
- Server down ho to bhi block bana rehta hai — bypass nahi possible
- **Jab tak naya APK install nahi, app kaam nahi karegi**
- Naya version install → fresh launch → versionCode match → app normal
- Aap panel se update off karo → users ka block uth jata hai
- Optional update chahiye to Force UNCHECK karo — phir "Later" button dikhega

---

## 5) FLOW (app khulte hi)

```
App open
   ↓
Announcement toast (panel ka message)
   ↓
Update check → FORCE = lock dialog (no cancel) / non-force = Update + Later
   ↓
Key check → saved key ya key screen
   ↓ (sahi key)
startApp()V chalega = TUMHARA APP
```

**1 key = 1 device.** Expiry/block panel se control hota hai.

---

## 6) PROBLEMS?

| Problem | Fix |
|---|---|
| ".locals" register error | `.locals` 2+ karo |
| App turant band | startApp()V banaya? usme original code dala? |
| "startApp nahi mila" toast | Method naam exactly `startApp`, public, no args |
| Network error | INTERNET permission? Panel chalu hai? Browser me `URL/api/app/announcement` test karo |
| Update dialog nahi aaya | App ka versionCode panel ke versionCode se CHHOTA hona chahiye |
| Purani KMJ-LIB conflict | Purani `com/kmj/lib` smali/dex APK se HATA do, sirf naya `com/kmjtips/core` rakho |
