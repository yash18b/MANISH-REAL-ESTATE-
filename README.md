# Property Tracker: setup guide

Three one-time steps: create the database (Firebase), put the files online (GitHub Pages), install on each phone.

## Step 1: Firebase (the shared database and login)

1. Go to https://console.firebase.google.com and sign in with a Google account.
2. Click **Create a project**, give it a name, and turn Google Analytics off.
3. In the left menu open **Build > Firestore Database > Create database**.
   - Choose a location near you (for India: **asia-south1 Mumbai**).
   - Choose **Production mode**.
4. Open the **Rules** tab, delete what is there, paste the contents of `firestore.rules` from this folder, and click **Publish**.
5. Open **Build > Authentication > Get started > Sign-in method**, and turn on **Email/Password**.
6. Still in Authentication, open the **Users** tab and click **Add user**. Create one email and password for each person (4 devices, 4 logins, or share one).
7. Important: in Authentication open **Settings > User actions** and **untick "Enable create (sign-up)"**. This stops strangers from creating their own accounts. Only the users you added can sign in.
8. Click the gear icon, then **Project settings**. Under **Your apps** click the web icon `</>`, give it a name, and click **Register app**.
9. Copy the values shown in `firebaseConfig` into `firebase-config.js` in this folder, replacing each `PASTE_...` text. Save the file.

## Step 2: GitHub Pages (the web link)

1. Go to https://github.com and sign in or create an account.
2. Click **New repository**, name it (for example `property-tracker`), set it to **Public**, and create it. (Free GitHub Pages needs a public repository. Your tenant data is not in the repository. It lives in Firebase behind the login.)
3. Click **Add file > Upload files**, drag in **all** files from this folder (including the edited `firebase-config.js`), and click **Commit changes**.
4. Go to **Settings > Pages**. Under **Branch** choose `main` and `/ (root)`, then **Save**.
5. After about a minute the link appears: `https://YOUR-USERNAME.github.io/property-tracker/`

## Step 3: Install on each phone

- **Android, Firefox or Chrome:** open the link, sign in, then open the browser menu (three dots) and choose **Install** (or **Add to Home screen**).
- **iPhone:** open the link in Safari, tap **Share > Add to Home Screen**.
- **To remove:** press and hold the icon and choose Uninstall or Remove, like any app.

## Updating the app later

Replace the changed files in the GitHub repository. To make phones pick up the new version, change `property-tracker-v1` to `property-tracker-v2` in `sw.js`. Phones update the next time the app is opened, sometimes after opening it twice.

## Play Store later

Once the link works, go to https://www.pwabuilder.com, paste the link, and download the Android package. You will need a Google Play developer account and a privacy policy (the app stores phone numbers).

## Notes

- Data from the earlier claude.ai version does not move across. Enter your properties again.
- Changes made offline are saved on the phone and sync when the internet returns.
- The Firebase free plan is more than enough for 4 devices.

## Business tab (brokerage receipts and books)

- Open the **Business** tab at the bottom. First tap **Add your business details** and enter your business name, phone, address, RERA number and GSTIN. These print on every receipt.
- **New brokerage receipt:** enter the client, the property, the brokerage amount, whether GST applies, and the amount received. Receipts are numbered automatically per financial year (for example BR/26-27/001).
- **Part payments:** if the client pays only part of the brokerage, tap **Receive balance** on that receipt later. The new receipt shows what was received earlier and the balance still pending.
- **Print or share:** open a receipt and tap **Print or save as PDF**, or **WhatsApp** to send a message to the client.
- **Books:** the Books section shows income and expenditure (brokerage received excluding GST, other income, expenses by category), assets and liabilities (pending brokerage, GST to pay, and your own entries) for the period you choose. Record GST you pay to the government as "GST paid" so the GST to pay figure goes down.
- These figures are for your own tracking. Confirm GST and tax treatment with your CA.
- If you already uploaded the earlier files to GitHub, replace `index.html` and `sw.js` with the new ones. The other files stay the same.
