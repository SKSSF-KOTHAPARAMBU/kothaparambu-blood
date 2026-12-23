# SKSSF കോതപറമ്പ് യൂണിറ്റ് — Blood Donor Registry: Setup

ഈ ഫോൾഡറിൽ മൂന്ന് ഫയലുകൾ ഉണ്ട്:

| File | എന്തിന് |
|---|---|
| `index.html` | വെബ്സൈറ്റ് മുഴുവൻ (ഒറ്റ ഫയൽ) |
| `database.rules.json` | Firebase database-ന്റെ സുരക്ഷാ നിയമങ്ങൾ |
| `SETUP.md` | ഈ ഗൈഡ് |

Firebase config ചേർക്കുന്നത് വരെ പേജ് **ഡെമോ മോഡിൽ** പ്രവർത്തിക്കും (വിവരങ്ങൾ ആ ബ്രൗസറിൽ മാത്രം). യഥാർത്ഥ ഉപയോഗത്തിന് താഴെയുള്ള 4 ഘട്ടങ്ങൾ ഒരു തവണ ചെയ്യണം. എല്ലാം സൗജന്യമാണ് (Firebase Spark plan + GitHub Pages). ഏകദേശം 20 മിനിറ്റ്.

---

## 1. Firebase project ഉണ്ടാക്കുക

1. <https://console.firebase.google.com> തുറന്ന് യൂണിറ്റിന്റെ പൊതു Gmail അക്കൗണ്ടിൽ ലോഗിൻ ചെയ്യുക (വ്യക്തിഗത അക്കൗണ്ട് ഒഴിവാക്കുക; ഭാരവാഹികൾ മാറുമ്പോൾ കൈമാറാൻ എളുപ്പം).
2. **Add project** → പേര്: `skssf-kothaparambu-blood` → Google Analytics വേണ്ട → Create.
3. **Build → Realtime Database → Create Database** → location: *Singapore (asia-southeast1)* → **Start in locked mode**.
4. Database-ന്റെ **Rules** ടാബ് തുറന്ന്, അവിടെയുള്ളത് മുഴുവൻ മായ്ച്ച്, `database.rules.json` ഫയലിലെ ഉള്ളടക്കം മുഴുവൻ paste ചെയ്ത് **Publish** അമർത്തുക.
5. **Build → Authentication → Get started → Email/Password → Enable → Save.**

## 2. Admin അക്കൗണ്ട് ഉണ്ടാക്കുക

1. **Authentication → Users → Add user** → അഡ്മിന്റെ email, password നൽകുക.
2. ആ user-ന്റെ വരിയിലെ **User UID** കോപ്പി ചെയ്യുക.
3. **Realtime Database → Data** ടാബിൽ root-ന് അടുത്തുള്ള **+** അമർത്തി:
   - Key: `admins` → അതിനുള്ളിൽ **+** → Key: *കോപ്പി ചെയ്ത UID*, Value: `true` → Add.

   ഇങ്ങനെ കാണണം:
   ```
   admins
     └─ AbCdEf123...UID : true
   ```
   `true` എന്നത് quotes ഇല്ലാതെ (boolean) നൽകണം.

കൂടുതൽ അഡ്മിന്മാരെ ചേർക്കാൻ ഇതേ രണ്ട് കാര്യങ്ങൾ ആവർത്തിക്കുക. ഒരാളെ ഒഴിവാക്കാൻ `admins`-ൽ നിന്ന് ആ UID delete ചെയ്യുക.

> Email/password ഉള്ളതുകൊണ്ട് മാത്രം ആർക്കും പട്ടിക കാണാൻ കഴിയില്ല. `admins` പട്ടികയിൽ UID ഉള്ളവർക്ക് മാത്രമേ ദാതാക്കളുടെ വിവരങ്ങൾ വായിക്കാനും തിരുത്താനും കഴിയൂ. അനുമതിയില്ലാത്ത അക്കൗണ്ടിൽ ലോഗിൻ ചെയ്താൽ പേജ് ആ UID കാണിക്കും; അത് `admins`-ൽ ചേർത്താൽ മതി.

## 3. Config `index.html`-ൽ ചേർക്കുക

1. Firebase console → ⚙ **Project settings → General → Your apps → `</>` (Web)** → app nickname നൽകി **Register app**.
2. കാണിക്കുന്ന `firebaseConfig`-ലെ മൂല്യങ്ങൾ `index.html`-ന്റെ മുകളിലുള്ള **SETTINGS** ഭാഗത്ത് ചേർക്കുക:

```js
window.REGISTRY_CONFIG = {
  firebase: {
    apiKey: "AIza...",
    authDomain: "skssf-kothaparambu-blood.firebaseapp.com",
    databaseURL: "https://skssf-kothaparambu-blood-default-rtdb.asia-southeast1.firebasedatabase.app",
    projectId: "skssf-kothaparambu-blood",
    appId: "1:...:web:..."
  },
  unitMl: "കോതപറമ്പ്",
  unitEn: "Kothaparambu",
  defaultDistrict: "Thrissur",
  siteUrl: ""   // സൈറ്റിന്റെ ലിങ്ക് കിട്ടിയ ശേഷം ഇവിടെ ചേർക്കാം
};
```

`databaseURL` config-ൽ കാണുന്നില്ലെങ്കിൽ Realtime Database പേജിന്റെ മുകളിലുള്ള ലിങ്ക് കോപ്പി ചെയ്യുക. `apiKey` പരസ്യമായാലും കുഴപ്പമില്ല; സുരക്ഷ നൽകുന്നത് ഘട്ടം 1-ലെ rules ആണ്.

യൂണിറ്റിന്റെ പേരിന്റെ സ്പെല്ലിംഗ് മാറ്റണമെങ്കിൽ `unitMl` / `unitEn` മാറ്റിയാൽ പേജിൽ എല്ലായിടത്തും മാറും.

## 4. GitHub Pages-ൽ ഇടുക

1. <https://github.com> → **New repository** → പേര് ഉദാ: `blood` → **Public** → Create.
2. **Add file → Upload files** → `index.html` upload ചെയ്ത് Commit.
3. **Settings → Pages → Branch: `main` / root → Save.**
4. ഒന്ന് രണ്ട് മിനിറ്റിനുള്ളിൽ ലിങ്ക് തയ്യാറാകും: `https://skssf-kothaparambu.github.io/kothaparambu-blood/`
5. Firebase console → **Authentication → Settings → Authorized domains → Add domain** → `skssf-kothaparambu.github.io` ചേർക്കുക.
6. ഈ ലിങ്ക് `siteUrl`-ൽ ചേർത്ത് `index.html` വീണ്ടും upload ചെയ്യുക (WhatsApp share സന്ദേശത്തിൽ ഈ ലിങ്ക് പോകും).

## പരിശോധന

- ലിങ്ക് തുറന്ന് ഒരു test രജിസ്ട്രേഷൻ നടത്തുക → "രജിസ്ട്രേഷൻ പൂർത്തിയായി" കാണണം.
- അതേ നമ്പറിൽ വീണ്ടും ശ്രമിക്കുക → "നേരത്തെ രജിസ്റ്റർ ചെയ്തിട്ടുണ്ട്" കാണണം.
- **അഡ്മിൻ** → ലോഗിൻ → test entry പട്ടികയിൽ കാണണം → **നീക്കുക** അമർത്തി കളയുക.

## ദിവസേനയുള്ള ഉപയോഗം (അഡ്മിൻ)

- **ആവശ്യമുള്ള രക്തഗ്രൂപ്പ്** അമർത്തുക → ആ ഗ്രൂപ്പുകാർ മാത്രം. "യോജിക്കുന്ന മറ്റ് ഗ്രൂപ്പുകളും" ടിക്ക് ചെയ്താൽ ആ രോഗിക്ക് നൽകാവുന്ന എല്ലാ ഗ്രൂപ്പുകാരും വരും.
- പച്ച **നൽകാം** = ഇപ്പോൾ രക്തം നൽകാം. മഞ്ഞ = അവസാനം നൽകിയിട്ട് 3 മാസം (സ്ത്രീകൾക്ക് 4 മാസം) ആയിട്ടില്ല; എത്ര ദിവസം ബാക്കിയെന്ന് കാണിക്കും.
- ഒരാൾ രക്തം നൽകിയാൽ **ഇന്ന് നൽകി** അമർത്തുക; തീയതി സ്വയം പുതുക്കും.
- **അടിയന്തര അഭ്യർത്ഥന തയ്യാറാക്കുക** → ഗ്രൂപ്പ്, ആശുപത്രി മുതലായവ നൽകിയാൽ WhatsApp സന്ദേശം തയ്യാറാകും.
- **Excel** / **പ്രിന്റ് / PDF** / **പട്ടിക കോപ്പി** → ഇപ്പോൾ കാണിക്കുന്ന പട്ടിക (ഫിൽട്ടർ അനുസരിച്ച്) എടുക്കാം.
- പാസ്‌വേഡ് മറന്നാൽ ലോഗിൻ പേജിലെ **പാസ്‌വേഡ് മറന്നോ?** അമർത്തുക.

## ഭാരവാഹികൾ മാറുമ്പോൾ

പഴയ പാസ്‌വേഡ് കൈമാറേണ്ടതില്ല. പുതിയ ആൾക്ക് ഘട്ടം 2 പ്രകാരം സ്വന്തം അക്കൗണ്ട് നൽകുക, പഴയ ആളുടെ UID `admins`-ൽ നിന്ന് നീക്കുക.

---

### English summary

1. Create a Firebase project; add a Realtime Database in locked mode; paste `database.rules.json` into its Rules tab and publish; enable Email/Password sign-in.
2. Add an admin user under Authentication, then add `admins/<that user's UID> = true` in the database. Only UIDs listed there can read or change donor records.
3. Register a Web app in Project settings and paste its config into the SETTINGS block at the top of `index.html`.
4. Upload `index.html` to a public GitHub repository, turn on GitHub Pages, and add `skssf-kothaparambu.github.io` to Authentication → Settings → Authorized domains.

While `apiKey` is empty the page runs in demo mode and stores data only in the visitor's own browser.
