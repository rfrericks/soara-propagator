# December 2026 Production Checklist

Draft assembled 2026-12-13 for publication Monday, December 14, 2026. Not published. Ray Frericks, K6NOV, has not proofed it. The review file is `Propagator-2026-12.pdf`, 16 pages, 978,690 bytes.

## Content

- [ ] President's Message received — not in the inbox. A placeholder box is in the issue for Dale Tyler, W6EDT.
- [ ] Membership meeting preview received and verified — no announcement arrived. The January 25, 2027 date, 6:30 PM, Murray Center, and 6:00 PM exams are in the section. The program and speaker are a placeholder.
- [x] SOARA Saturday report received — Ed WA6ED, November 21 at Gilleran Park, 14 attendees, seven photos, and the December 19 announcement. Full text is in the issue.
- [ ] Announcements and volunteer opportunities included — the Holiday Party recap and pictures are a placeholder. The party date (Friday, December 4, 2026) is in that box. Ed's December 19 announcement is in his report, not a separate club-news item.
- [x] Feature article(s) received — Temple Hill Activated (KN6HI / KO6CZG), wording approved by Ray 2026-11-09. Stronger 18650 Battery Holder (WA6ED PDF, full text, original byline).
- [ ] Recommended links received and tested; `recommended_links.py check` confirms none were previously recommended — none were submitted. The section is a placeholder. `recommended_links.py check` on 2026-12-13 reported no entries. Not registered.
- [ ] Treasurer's report received and approved — the marked block is typeset and the figures tie. `approved_for_publication` stays false. This draft is not that sign-off. Needs Ray's approval before the section runs. No ledger spreadsheet is in the repo.
- [ ] This-month and next-month calendars verified — rows are sourced (see `calendar.md`). Not re-checked against soara.org. December board meeting and December exams are left off. The January board meeting is Monday, February 1, 2027, outside these two months, and is not in the printed tables. Winter Field Day is not in the guide or prior issues and was not added.
- [x] Evergreen club information reviewed against `shared/club-information.md` and set in the same form as the November issue. Not re-checked against soara.org for this draft.

## Editing and Fact Check

- [x] Names and callsigns verified against callook.info on 2026-12-13 where a person is named (see the SOARA Saturday editor notes). One name was not changed: Ed wrote "KO6POE Chris"; the licensee is Jessica R Potts.
- [ ] Dates, times, locations, and contacts verified — the printed rows are sourced, and the items left off are listed above, so this stays unchecked until Ray confirms them. November 21 is printed as Gilleran Park, which is what Ed's recap says. The November issue had announced that Saturday at the Murray Center.
- [ ] Technical claims and regulatory guidance checked — the 18650 article is printed as written. Dimensions, stress estimates, and print settings were not re-tested. Temple Hill wording was already approved and was not rewritten.
- [x] Links tested — no new article links. https://www.soara.org returned HTTP 200 on 2026-12-13. Recommended Links has no URLs.
- [ ] Contributor permissions and credits confirmed — photo credit lines were added from the submissions. Ray should confirm.
- [x] Image captions and credits included. Ed's caption sentences were kept. The battery-box lid had no caption in the email; a close-up line was added and is flagged in his submission.
- [x] Spelling, grammar, and formatting reviewed. Mechanical date and time formatting in Ed's report is listed in his submission. Wording that might be wrong was not changed.

## Publication

- [x] PDF rendered: `python tools/build_pdf.py issues/2026-12/newsletter.md`
- [x] "In This Issue" list, masthead, captions, tables, and page breaks look right
- [ ] Final proof reviewed by a second person
- [x] Final PDF filename is `Propagator-2026-12.pdf`
- [x] PDF links and images checked
- [ ] Newsletter published to website
- [x] Announcement email generated: `python tools/build_announcement.py issues/2026-12/newsletter.md` (see `templates/announcement-email.md`). Not sent.
- [ ] Newsletter announcement sent
- [ ] Published PDF archived in `reference/`
- [ ] Next issue folder created

`tools/compress_pdf.py` stopped at 1,650,238 bytes. A second pass recompressed the fifteen photographs only (JPEG, longest side 880 px, quality 44) and left the masthead logo alone. No text was changed. Final file: 16 pages, 978,690 bytes.

## Draft notes (2026-12-13)

### In the issue

- Upcoming events (December 2026 and January 2027)
- President's Message placeholder (Dale Tyler, W6EDT)
- Membership meeting facts for Monday, January 25, 2027, with the program and speaker as a placeholder
- SOARA Saturday report, Ed Barnes, WA6ED, November 21, seven photos, December 19 announcement, and the 2027 wish list
- Club news placeholder: Holiday Party recap and pictures (Friday, December 4, 2026)
- Recommended Links placeholder
- Feature: Temple Hill Activated, approved wording, four photos
- Feature: Ed Barnes, WA6ED, "A Stronger 18650 Battery Holder, Designed from Photos and Calipers," full article, byline "Written by Claude Opus 5.5 | Prompted by Ed, WA6ED | December 2026," four figures
- Treasurer's Report from the Propagator block only, October 1 through November 30, 2026. Not approved.
- SOARA Information from `shared/club-information.md`

### Not in the issue

- Mark's line "Posted to SOTA, first time this year so got credit!" It is not in the approved Temple Hill wording, and it was not added.
- A callsign for the Alta Loma SSB contact. The approved wording says "a station in Alta Loma" and does not name the station. No callsign is in the source.
- Ron's full ledger workbook, and the CD and checking figures in his email. Only the marked block is printed.
- Winter Field Day. Not mentioned in the generation guide or in prior issues.
- A December board meeting, December license exams, and a board meeting inside January. See `calendar.md`.
- Recommended links were not registered. Nothing was copied to `reference/`. No January issue folder was created.

### Treasurer

Needs Ray's approval before this section is final. Tie-out is in `submissions/treasurers-report-k0pge.md`. Income, expenses, net, and ending cash close for both years. Beginning cash October 1, 2026, $25,243.07, matches the October issue's September 30 ending cash. `approved_for_publication` is false.
