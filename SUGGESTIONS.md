# Suggested changes (branch: itinerary-showcase)

Suggestions only — nothing here changes `main`. The `/showcase` page on this
branch implements the story version; the rest is for the user to pick from.

## Content accuracy (do these first)
1. **AURA day is wrong on the stamps.** Dec 27 AURA was greyed out on Fever
   (Dec 23 check); Mon Dec 28 7:30pm was selectable. Either book Dec 28 and
   move AURA copy from Day 2 to Day 3, or label it "planned, date flexible"
   everywhere (showcase does the latter). Don't present it as booked.
2. **Stamp dates say JAN.26–JAN.31 for December days.** Kept verbatim from
   the Figma design; change December stamps to DEC.26–DEC.31.
3. **Copy typos kept verbatim** ("Basilca", "Sacret Heart of Jesus Chruch",
   "Once last quick sleep"). Fix in the day pages.
4. **Ferris wheel + museum are booked** (times unknown) but the site doesn't
   say so. Add a small "booked" badge on Dec 31 once times are known.
5. **Booked vs planned labels** on every day (showcase has them) so family
   viewers don't read plans as reservations.

## Trip gaps the site could surface (private version only)
6. **Dec 30 luggage gap:** Quebec City checkout 11am, train 5:41pm, no
   storage listed. Add a private note/reminder, or message the host.
7. **Arrival night Dec 26:** land 11:34pm, keypad check-in ends 2am —
   taxi/Uber door-to-door beats 747 bus + metro. A private "arrival" card
   on Day 1 would help on the night.
8. **Couple nails** still undecided (Calgary Dec 23 vs Montreal Dec 27/28);
   if Montreal, it slots into Day 2/3 — add to that day once booked.
9. **New Year's Eve food:** roaming is the plan; eat early (~5:30–6pm)
   before the rush, L'Express as late walk-in fallback. Worth a Day 6 note.
10. **Grand Minuit midnight** is free general admission; VIP was optional.
    Say "free, outdoors, dress warm" on Day 6 so expectations are set.

## Site/design improvements
11. **Reels on day pages:** the showcase proves tap-to-play Instagram embeds
    in the stamp style; adding one reel per day page would make each stamp
    feel alive. Keep fallback "Open in Instagram" links (embeds can fail).
12. **Presenter mode:** a `/showcase` scroll story (this branch) for showing
    family, separate from the stamp grid. Link is the "Our story" pill.
13. **Mobile header** title sits tight against "Created by:" — give it
    breathing room / smaller handwriting on small screens.
14. **Day hero border** extends slightly past the title on the right
    (pre-existing in export) — trim to match title width.
15. **Accessibility:** 8 a11y warnings in `npm run check` (mostly generated
    markup); add alt text / aria labels where cheap, honour
    prefers-reduced-motion (layout already partly does).
16. **Performance:** home page component is ~2.3MB of inline SVG across
    three breakpoints. Splitting breakpoints or externalising stamp artwork
    would cut first load a lot on mobile data.
17. **Share preview:** add Open Graph title/image so the link previews
    nicely when sent to family (envelope photo + "Jay & Allyssa — Montreal").
18. **Countdown / "today" stamp highlight** during Dec 26–Jan 3 so the site
    doubles as a trip companion, not just a plan.
