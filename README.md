# CBS FC Practice Sign-ups: self-hosted version

This is a single page (`index.html`) that runs on **Firebase** (free Spark plan) for the database and Google sign-in. You can host it free on **Vercel** or **GitHub Pages**. Setup takes about 15 minutes, and none of it needs a credit card.

## 1. Create the Firebase project
1. Go to https://console.firebase.google.com, choose **Add project**, name it (e.g. `cbs-fc`), and skip Google Analytics.
2. **Build → Firestore Database → Create database**. Choose **production mode** and a US location (e.g. `nam5`).
3. **Build → Authentication → Get started → Sign-in method → Google → Enable**, pick a support email and save.

## 2. Connect the page
1. **Project settings (gear icon) → General → Your apps → Web (`</>`)**. Register an app called `cbs-fc` (no Firebase Hosting needed).
2. Copy the `firebaseConfig` values it shows into `FIREBASE_CONFIG` near the top of the script in `index.html`, replacing every `PASTE_…` value. These values aren't secret; the security rules control access.

## 3. Lock it down and make yourself board
1. **Firestore → Rules**: replace everything with the contents of `firestore.rules`, then click **Publish**.
2. **Firestore → Data → Start collection**:
   - Collection ID: `config`
   - Document ID: `board`
   - Field: `emails`, type **array**, with one string per board member's Google email, in **lowercase** (e.g. `name@gsb.columbia.edu`).
   To add or remove board members later, edit this array in the console.

## 4. Put it online (pick one)
**Vercel**
1. Put `index.html` in a GitHub repo, then on https://vercel.com choose **Add New → Project**, import the repo and deploy (no build settings needed).
2. Your site goes live at something like `cbs-fc.vercel.app`.

**GitHub Pages**
1. Create a public repo, upload `index.html`, then go to **Settings → Pages → Deploy from branch → main / root**.
2. Your site goes live at `yourname.github.io/reponame`.

## 5. Allow sign-in from your web address
In **Firebase → Authentication → Settings → Authorized domains → Add domain**, enter your site's domain (e.g. `cbs-fc.vercel.app` or `yourname.github.io`). Without this step, the Google sign-in pop-up fails.

## 6. First run
Open the site, sign in with the Google account you put on the board list, pick your name ("add yourself as a new player") and upload a profile photo. The **Board view** banner and **Members** tab will appear. Add the roster on the Members tab, then share the link with the club.

---

### How it works
- **Sign-in:** members must use a Columbia Google account (an email ending in `columbia.edu`, e.g. `@columbia.edu` or `@gsb.columbia.edu`). Board members (listed in `config/board`) can use any Google account.
- **One account, one name:** the first time someone signs in, they pick their name and it's linked to that Google account for good (a record in `claims`). Nobody else can claim that name, and members can't switch names. Board members can unlink an account on the Members tab.
- **Duplicate check:** new players whose name looks like an existing member's get asked "Is one of these you?" first.
- **Profile photo required:** everyone uploads their own photo before they can sign up for practice. Photos are stored as small 128 px images in the `photos` collection, so no paid Storage bucket is needed.
- **Leaderboard:** every member can see practices attended (kept in `club/stats`). No-show counts, levels and positions stay board-only.

### Free-plan limits (as of Firebase's Spark plan)
Roughly 50,000 reads and 20,000 writes per day, which is far more than 3 practices a week with about 60 members will use. If you hit a limit, the page says so, and the counters reset daily.

### Known limitation
Members can only edit their own sign-up record, but a technically savvy member could hand-edit their sign-up timestamp to jump the waitlist (the claude.ai version had the same gap). The rules limit what fields they can write; if it ever matters, timestamps can be moved to a Cloud Function, which requires the paid plan.
