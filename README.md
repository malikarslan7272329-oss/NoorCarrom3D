# Noor Carrom 3D
## APK banana
1. Zip extract karein, saari files GitHub repo mein upload karein (.github/workflows/build.yml zaroor ho).
2. Actions tab > Build app > Run workflow. Artifact "NoorCarrom3D" download karein.
## Play Store ke liye signed AAB
Key banayein (aik dafa, mehfooz rakhein):
    keytool -genkeypair -v -keystore upload.jks -alias upload -keyalg RSA -keysize 2048 -validity 10000
    base64 -w0 upload.jks
Repo > Settings > Secrets and variables > Actions mein add karein:
KEYSTORE_BASE64, KEYSTORE_PASSWORD, KEY_ALIAS (upload), KEY_PASSWORD
upload.jks kabhi repo mein na daalein.
## Play Console
- privacy-policy.html ko public link par rakhein (e.g. GitHub Pages)
- Data safety: no data collected. Ads: No.
- Screenshots (kam az kam 2), feature graphic 1024x500, content rating form
- Har update par versionCode barhayein
