# NYANSATEK Clinic

Patient queue, appointments, patient records with vitals and allergies, diagnoses, printed prescriptions, fees and payments.
Served at https://webstar-7.github.io/clinic/ and sold through https://nyansatek.systems/product-clinic.html (GH₵500/month, GH₵5,000/year).

- **Live edition** (default): owners sign in with their email, staff with a username the owner creates in Settings › Users.
  Roles: Administrator, Doctor and Front desk (front desk staff do not see diagnoses, vitals or prescriptions).
  Data lives in the shared business-apps backend in the nyansatek-misc Supabase project (`public.biz_*`), with a copy on the device for offline use.
- **Demo** (`#demo`): the sample clinic, stored only in the browser. The Template Apps tile in Resources opens this.

`cloud.js` is the sign-in, sync and offline layer shared by all the business apps (the copy in the accounts repo is the original).
