# App Store Privacy Label Checklist — Coach Memory

Status: draft checklist for CJ. Legal review required before updating App Store Connect.

## Scope

Coach memory stores pickleball training facts from chat, notes marked for AI, and session feedback. Anthropic processes new source content nightly and returns short training facts. Health facts are stored only with health-data consent, are not shared with coaches, and are deleted when the user deletes them, requests deletion, withdraws AI consent, deletes the account, or has no activity for 12 months.

## Privacy label entries to confirm in App Store Connect

| Data type | Examples for Coach memory | Linked to user | Purposes | Tracking |
|---|---|---:|---|---:|
| Other User Content | Chat messages, notes marked for AI, session feedback, and the resulting Coach memory training facts | Yes | App Functionality; Product Personalization | No |
| Health | Self-reported injury or pain limits remembered only with health-data consent | Yes | App Functionality; Product Personalization | No |
| User ID | PicklePath account ID used to associate AI consent, source content, and Coach memory facts with the account | Yes | App Functionality; Product Personalization | No |

## CJ checklist

- [ ] Confirm App Store Connect includes **Other User Content**.
- [ ] Confirm App Store Connect includes **Health** for self-reported injury or pain limits used by Coach memory only with health-data consent.
- [ ] Confirm App Store Connect includes **User ID**.
- [ ] Confirm each checked type is marked **linked to the user**.
- [ ] Confirm purposes include **App Functionality** and **Product Personalization**.
- [ ] Confirm none of these Coach memory uses are marked as **tracking**.
- [ ] Confirm no advertising or third-party tracking purpose is selected for Coach memory.
- [ ] Route the final App Store Connect answers and the privacy policy update through legal review before release.
