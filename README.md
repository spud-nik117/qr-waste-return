# Clean Return 🐪

**Rewarding visitors for bringing their waste back from Al Dhafra's desert camps and beaches, and mapping where waste is left behind.**

Built for the **Tatweer Hackathon Edition 2 — Track 1: Environment** ("Protecting Al Dhafra's water and nature").

> Status: in development (December 2026). Pilot planned at the Liwa International Festival camps around Tal Moreeb.

---

## Our mission

To keep plastic out of Al Dhafra's desert and coast, so that camels, wildlife and the people who love these places can keep enjoying them. We want returning your trash to be easy, rewarded and measured.

---

## The problem

Every winter, large numbers of visitors camp in Al Dhafra's desert. The Liwa International Festival alone attracted more than 700,000 visitors over 23 days last year ([TradeArabia](https://tradearabia.com/News/488185)). The 2026–27 edition runs from **11 December 2026 to 2 January 2027** around Tal Moreeb ([WAM](https://www.wam.ae/en/article/c2szuiq-liwa-international-festival-2027-take-place-dhafra)).

When campers leave, plastic and other waste is often left behind in the sand. Campers themselves describe it as a problem that repeats every season ([Khaleej Times](https://www.khaleejtimes.com/uae/why-young-residents-lifting-heavy-trash-bags-desert-clean)).

That plastic does real harm:

- A study in the *Journal of Arid Environments* estimated that about **1 in 100 camel deaths in the UAE** is caused by eating plastic waste left by campers or litter ([The National](https://www.thenationalnews.com/uae/environment/uae-recycling-hundreds-of-uae-camels-have-died-from-eating-plastic-bags-study-shows-1.1117788)).
- Plastic masses found in camel stomachs can weigh **up to 53 kg** (same source).
- Camels are central to Al Dhafra's heritage and economy.

**What's missing today**

- Current efforts focus on awareness campaigns, inspections and volunteer clean-ups ([Tadweer](https://www.tadweer.ae/media/tadweer-group-champions-behavioural-change-to-unlock-the-value-of-waste-at-liwa-international-festival---tel-mureeb)).
- Reward-based recycling apps exist, but they collect sorted recyclables from homes in cities, not from the open desert.
- Campers have no easy reason to bring their waste back.
- No one has data on which camping areas are left clean and which are left polluted.

---

## Our solution

**Clean Return** gives every visitor a QR-coded waste bag. When they return the full bag at a drop point, they get a reward from a local business. Each bag is linked to the area it came from, which builds a live map of where waste is collected and where it is being left behind.

### How it works

1. **Pick up a bag** at a camp entrance, a partner shop or our stall.
2. **Scan the QR code** to register the bag to a camping area. No personal data is required.
3. **Use the bag** during your stay.
4. **Drop it off** at a drop point when you leave, and scan again with a photo. The partner weighs the bag.
5. **Get a reward**, such as a discount at a local Al Dhafra shop.
6. **The dashboard updates live:** bags handed out, bags returned, return rate and total kg collected.

### Key features

- Unique QR code for every bag
- Register and return pages (photo + weight)
- Reward codes from local partner businesses
- Partner page to confirm each return
- Public dashboard with live totals
- Map of collection by area: where bags come back, and where they don't
- Cheat protection: one reward per bag, partner confirmation, minimum weight
- Works in any phone browser, no app download needed

---

## Who benefits

| Who | How they benefit |
| --- | --- |
| Camels and desert wildlife | Less plastic in the places they graze |
| Camel owners and farmers | Healthier animals, cleaner land |
| Visitors and campers | Cleaner campsites and a reward for doing the right thing |
| Local shops and camps in Al Dhafra | New customers through rewards |
| EAD, Tadweer, the municipality and event organizers | Live data on where waste is collected and where clean-up is needed |

---

## Why it's different

| | Existing solutions | Clean Return |
| --- | --- | --- |
| Awareness campaigns and inspections | Tell people what to do | Gives people a reason to act, and measures the result |
| Volunteer clean-ups | Collect waste after it's left | Prevents waste being left in the first place |
| Reward recycling apps (e.g. Go RECAPP) | Doorstep pickup of sorted recyclables in cities | Works in the open desert and on beaches, where there is no doorstep |
| Data | Individual recycling records | A map of which areas return waste and which leave it behind |

---

## Expected impact

We will report real numbers from our pilot, including:

- Number of bags handed out and returned
- Return rate (%)
- Kilograms of waste collected
- Camping areas covered
- Visitor feedback (anonymized)
- Local partner businesses involved

---

## Sustainability

- **Low cost:** bags and QR stickers are cheap, and the web app runs on free or low-cost hosting.
- **Rewards pay for themselves:** partner shops fund rewards because they bring in customers.
- **All year:** desert camping in winter, beaches and coastal camping outside camping season, and festivals and events year-round.
- **Reusable:** the system is open source, so any camp operator, municipality or event can run it.

---

## Roadmap

- [x] Problem research and Check-in 1
- [ ] QR bag system and dashboard (MVP)
- [ ] Partner drop points in Liwa
- [ ] Pilot at Liwa International Festival camps
- [ ] User testing and feedback
- [ ] Waste map by area
- [ ] Expansion to Al Dhafra's beaches and other visitor spots

---

## Privacy

- We collect personal data **only with consent**.
- Phone numbers are optional and used only to send rewards.
- All names are removed from data and feedback published in this repository.

---

## Tech stack

- Mobile-friendly web app (no download needed)
- QR code generation for each bag
- Google Sheets or a free database for logging
- Hosted on free hosting

*(To be updated as the build progresses.)*

---

## Repository structure

```
/src            Source code
/proof          Anonymized pilot data, photos, recordings and feedback
/partnership    Proof of partnership with local Al Dhafra entities
EXISTING_SOLUTIONS.md   What already exists and how we differ
AI_TOOLS.md             AI tools used and what for
SUSTAINABILITY.md       Costs, funding and long-term plan
```

---

## Team

- Amal — [role]
- Christy — [role]
- [Name] — [role]

Mechanical engineering and computing students at Abu Dhabi University, Al Ain.

---

## AI tools used

AI tools were used for research and planning. A full list is in `AI_TOOLS.md`, as required by the hackathon.

---

## License

MIT License. This project is open source, as required by the Tatweer Hackathon.
