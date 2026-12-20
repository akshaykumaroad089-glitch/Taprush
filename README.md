# Tap Rush: Android app banane ke steps

## Pehle se chahiye
1. Computer par Node.js aur Android Studio install karein.
2. AdMob account (admob.google.com) banayein aur app add karein. Wahan se aapko App ID aur ad unit IDs milenge.

## Steps
1. Is folder mein terminal kholein: `npm install`
2. `npx cap add android`
3. `npx cap sync`
4. `android/app/src/main/AndroidManifest.xml` mein `<application>` ke andar yeh line add karein
   (yeh aapka asli AdMob App ID hai):
   `<meta-data android:name="com.google.android.gms.ads.APPLICATION_ID" android:value="ca-app-pub-8922916995748009~8971403072"/>`
5. `npx cap open android`, phir Android Studio mein phone par Run karein.

## Asli ads lagana
`www/index.html` mein `BANNER_ID` aur `REWARD_ID` (upar script mein) ko apne AdMob ad unit IDs se badlein,
aur AndroidManifest wale TEST App ID ko apne App ID se. Test ads par khud click na karein jab asli ID lag jaye,
warna account ban ho sakta hai.

## Play Store
- `appId` (capacitor.config.json) ko apne naam se badlein.
- Android Studio: Build > Generate Signed Bundle. Play Console par upload karein (ek baar ki developer fee lagti hai).
- Privacy policy page zaroori hai (ads data use karte hain).

## Dhyan dein
- App mein leaderboard abhi sirf **us phone par** hai. Sab players ka shared leaderboard ke liye
  server chahiye (jaise Firebase). Chahein to main woh jodne mein madad kar sakta hoon.
- Is app mein player paise nahi lagate, sirf ads se kamai hai.

## Revenue share (40% players / 60% aap): Firebase setup
1. console.firebase.google.com par project banayein, Authentication mein **Anonymous** on karein, Firestore Database banayein.
2. Project settings se web app ka config copy karke `www/index.html` mein `const FB_CONFIG=null;` ki jagah paste karein.
3. Firestore > Rules mein `firestore.rules` ki file paste karke Publish karein.
4. **Har mahine ke end par:**
   - AdMob se us mahine ki asli kamai dekhein (paisa aap tak aa jaye).
   - Firestore mein `players` collection ke sab `points` jod kar total nikalein.
   - `config/pool` document mein `pool` (kamai ka 40%, PKR mein) aur `total` (sab players ke points) likh dein.
   - `withdrawals` collection mein payout requests dekh kar JazzCash/Easypaisa se bhejein.
5. Players ko minimum 500 PKR se kam ki payout nahi milti (app mein check hai).

## Dhyan
- Points phone se aate hain, isliye cheating mumkin hai. Shak wale accounts (bahut zyada points) payout se pehle khud check karein.
- Players ko kabhi ad click karne ko na kahein (AdMob policy).
- Paisa bhejne par apne mulk ke tax aur ID rules dekhein.

## Computer ke bina APK banana (GitHub se, phone par bhi)
1. github.com par free account banayein, naya repository banayein.
2. Is zip ki files repository mein daalein (Add file > Upload files): `package.json`, `capacitor.config.json`, `www/index.html`, `firestore.rules`.
3. Add file > Create new file, naam likhein `.github/workflows/build.yml` aur is zip ki wahi file paste karein.
4. Actions tab > "Build APK" > Run workflow. 5-10 minute baad **Artifacts** mein `tap-rush-apk` download karein.
5. Zip khol kar `app-debug.apk` phone mein install karein (Unknown sources allow karna padega).
Yeh debug APK hai, dost ko test ke liye bhej sakte hain. Play Store ke liye signed AAB chahiye (Android Studio se).
