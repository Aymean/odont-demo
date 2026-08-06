# Handoff — Odont Dental Clinic
Niche: dentist
Primary language: Arabic
Old site: http://www.odont.sa/
New demo (local): demos-odont/index.html
GitHub repo: https://github.com/Aymean/odont-demo
Intended live URL: https://odont.zaylogear.com/
Real WhatsApp: +966112322100
Real phone: 9200 00321
Real email: info@odont.sa
Socials: https://www.instagram.com/odont.sa/ | https://www.facebook.com/p/Odont-Dental-Clinic-100075736576215/ | https://www.snapchat.com/add/odont.clinics
Key real facts used:
- Google rating 4.5★ from 210 reviews — cross-verified against two independent live sources (top-rated.online: "4.50 (209 reviews)"), not just the CSV. The site's own JSON-LD claimed a fake 4.8/150 — ignored as boilerplate.
- 20 real doctors/specialists with real names and specialties, sourced from the clinic's own "Meet Our Doctors" modal on odont.sa (e.g. Dr. Ahmed Al-Hussain — Maxillofacial Surgery & Implants, Dr. Noura Al-Ajaji — Restorative & Cosmetic Dentistry, Fahda Al-Waeel — Oral Health Specialist). No photos were fabricated or misattributed — used initials avatars instead of guessing which stock/generic photo belongs to which doctor.
- 5 real before/after case studies used with doctor names exactly as baked into the clinic's own source images (Dr. Noura Al-Ajaji, Dr. Mohammed Al-Jameel, Dr. Samah Al-Furaiji, Dr. Adnan Al-Maghlouth, plus one unattributed "Cosmetic Fillings" case).
- 9 real service departments with the clinic's own real sub-service lists (Preventive Care, Oral & Maxillofacial Surgery, Restorative/Root Canal, Cosmetic Dentistry, Orthodontics, Prosthodontics, TMJ, Pediatric Dentistry, Periodontics & Implants).
- Real address confirmed: Al-Worood district, King Abdullah Rd / King Abdulaziz Rd intersection, Riyadh — matches the CSV and the clinic's own site text.
- Independent single clinic, not a chain — confirmed via their own "one clinic" positioning copy.
- Operating hours were NOT used anywhere on the demo: the clinic's own site displays no visible hours, its JSON-LD hours block is part of the same fake/boilerplate schema described below, and a third-party directory gave yet another conflicting set of hours — no reliable source existed, so no hours claim was made (matches the hard no-fabrication rule).
New sections added vs old site:
- The CSV's "no HTTPS" claim is FALSE — verified directly: odont.sa serves a valid, current Let's Encrypt certificate and 301-redirects HTTP to HTTPS. Do NOT use this claim in outreach.
- Real, verifiable, and more useful flaw found instead: the clinic's own website WhatsApp button (wa.me/920000321, their main phone number reused as WhatsApp) is broken — WhatsApp's own og:title for that link returns the generic "Share on WhatsApp" fallback, meaning it is not a valid registered WhatsApp Business account. Their real working WhatsApp (confirmed via a valid og:title of "Odont dental clinic") is a different number, +966112322100, found on their own Instagram/Linktree. This demo uses the verified working number everywhere. Worth leading outreach with this instead of HTTPS.
- Also found: the clinic's own site embeds fake/boilerplate JSON-LD structured data (wrong phone +966-11-234-5678, wrong email domain info@odont-clinic.com, wrong street "King Fahd Street", generic default Riyadh coordinates, and a fabricated 4.8/150 rating) — meaning Google/search engines may be shown incorrect contact info for the clinic. This demo's JSON-LD uses their real, correct data throughout.
- Added a full team/doctors directory (20 real names + specialties) — the old site only exposes this list inside a plain-text popup modal with zero photos or individual booking; the demo gives every doctor a proper card with a one-tap "book with this doctor" WhatsApp deep link.
- Added a real, curated before/after case gallery with clear doctor attribution as dedicated cards — the old site's before/after gallery is a raw, uncaptioned image carousel.
- Added a proper "Inside the Clinic" photo gallery (reception, 3D imaging, microscope root canal work, sterilization equipment, hygiene, clear aligners) using real clinic photography that exists on their site but was never organized as its own section.
- Added a live Google Maps embed of the real address (their site only shows a static screenshot image, not an interactive map).
- Added a real working booking form that builds a prefilled WhatsApp message (name, phone, service, date, time, notes) and opens the verified working WhatsApp number — a genuine functioning flow, not a fake success message.
- Full AR/EN bilingual toggle (old site's own EN version was not evaluated as primary — Arabic confirmed as the dominant language from their real site/socials).
