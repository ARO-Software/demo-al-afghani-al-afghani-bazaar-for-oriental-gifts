# بازار الأفغاني للتحف الشرقية — Al Afghani Bazaar for Oriental Gifts

Demo website built by **ARO Solutions**.

- **Business:** بازار الأفغاني للتحف الشرقية — الصويفية · Al Afghani Bazaar for Oriental Gifts
- **Category:** Jewelry store + oriental gifts / antiques / oriental treasures bazaar
- **pitch_type:** site
- **Build date:** 2026-07-01
- **Demo URL:** https://aro-software.github.io/demo-al-afghani-al-afghani-bazaar-for-oriental-gifts/
- **Location:** Abd Ar Rahim Al Hajj Muhammad St 15, Sweifieh, Amman, Jordan (الصويفية)
- **Phone / WhatsApp:** +962 7 9568 9092 · https://wa.me/962795689092
- **Rating:** 5.0★

## Notes
- Single-page, static, no backend. Arabic-first, full RTL (`<html lang="ar" dir="rtl">`).
- Art direction: **"Museum of the Orient"** — deep midnight-emerald + lantern gold, garnet
  accents, hand-drawn arabesque motifs, brass hairline rules. Fonts: Amiri (Arabic display),
  Cairo (Arabic body), Marcellus (Latin accents).
- Sections: hero · نبذة · المجموعات (jewelry / antiques / silverware / gifts) · gallery
  (5 real photos) · ساعات العمل والموقع (hours + Google Maps iframe + Directions button) ·
  تواصل معنا (WhatsApp CTA + tel:).
- Motion (IntersectionObserver reveals, sticky condensing header, Ken-Burns hero, hover
  zoom) is gated behind `prefers-reduced-motion: no-preference`.
- Photos optimized locally via `sips` (longest edge ~1600px, q70) into `assets/`.
- No trackers, no analytics, no localStorage.
- Footer credits ARO Solutions and cites Khalili Jewellery as portfolio proof.
