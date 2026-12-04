# Indian RAW Auto Driver 3D — Web App Starter

यह GitHub पर होस्ट होने वाला शुरुआती responsive web app है। इसमें Firebase Email/Password signup, login, password reset और logout है।

## 1. Firebase तैयार करें
1. https://console.firebase.google.com/ पर नया project बनाएँ।
2. Project में Web App जोड़ें और Firebase config कॉपी करें।
3. `js/firebase-config.js` में `YOUR_...` placeholders बदलें।
4. Firebase Console → Authentication → Sign-in method में **Email/Password** enable करें।
5. Authentication → Settings → Authorized domains में अपना GitHub Pages domain जोड़ें, जैसे `YOUR-USERNAME.github.io`।

## 2. GitHub पर डालें
इस folder के अंदर terminal खोलें और चलाएँ:

```bash
git init
git add .
git commit -m "Add Indian RAW Auto Driver web app"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPOSITORY.git
git push -u origin main
```

## 3. GitHub Pages चालू करें
GitHub repository → Settings → Pages → Build and deployment → Deploy from a branch चुनें।
Branch `main`, folder `/ (root)` चुनकर Save करें। कुछ मिनट बाद Pages URL मिलेगा।

## 4. स्थानीय रूप से चलाएँ
ES modules के कारण `index.html` को सीधे file:// से न खोलें। VS Code में Live Server extension या कोई local static server चलाएँ।

## सुरक्षा नोट
- Firebase web config सामान्यतः client-side होती है; इसे server secret न समझें।
- कभी भी service-account JSON या private server key GitHub पर commit न करें।
- इस starter में अभी गेम सेव करने वाला database, admin panel और 3D gameplay शामिल नहीं हैं।
- Admin access को केवल frontend में छिपाकर सुरक्षित नहीं बनाया जा सकता। उसके लिए Firebase Admin SDK वाला trusted backend और server-side role checks चाहिए।


## Hidden Admin Login
- Header के `IR` logo पर लगातार 4 बार tap करने से Admin Login panel खुलेगा।
- Members सामान्य Login/Sign up का उपयोग करेंगे।
- Admin प्रवेश के लिए Firebase Authentication अकाउंट के साथ `admin: true` custom claim आवश्यक है।
- यह claim केवल trusted backend / Cloud Function में Firebase Admin SDK से सेट करें। Browser code में admin password या role hardcode न करें।
- इस starter में custom claim बनाने वाला backend शामिल नहीं है; claim के बिना कोई user Admin Dashboard नहीं खोल पाएगा।


## Project Firebase config
Firebase Web App config supplied for project `indian-raw-auto-driver-3d` is installed in `js/firebase-config.js`. The designated admin sign-in email is `munishsaxena931998@gmail.com`. This email check is only an extra UI gate; the Admin SDK custom claim `admin: true` remains mandatory for actual admin authorization.
