# December 2026 Production Checklist

Published Monday, December 14, 2026. Ray Frericks, K6NOV, uploaded the PDF to soara.org and posted the groups.io notice that evening. The file he published is `Propagator-2026-12.pdf`, 18 pages, 881,014 bytes. Ray signed off the content, including the Treasurer's Report, on December 14. Holiday Party recap and Recommended Links were dropped for this month only; Recommended Links resumes in January.

## Content

- [x] President's Message received — Dale Tyler, W6EDT, December 13 .docx. Printed complete, including "iem" and both addresses. Not proofed. See his submission.
- [x] Membership meeting preview received and verified — Greg Unruh, WE4BY, soara.org post of December 6, 2026, copied verbatim (BEACON, Randy Luebke, WA4SKI / WSHI290). The January 25 date, 6:30 PM, Murray Center, and 6:00 PM exams were already in the section and were kept. Those exam lines are not in Greg's post.
- [x] SOARA Saturday report received — Ed WA6ED, November 21 at Gilleran Park, 14 attendees, seven photos, and the December 19 announcement. Full text is in the issue.
- [x] Announcements and volunteer opportunities included — Dale's January 2027 auction list is under Club News, in two columns, spellings unchanged, empty row dropped. Ed's December 19 announcement is in his report. Ray dropped the Holiday Party recap and pictures for December on 2026-12-14. Dale's message still describes the party.
- [x] Feature article(s) received — Temple Hill Activated (KN6HI / KO6CZG), wording approved by Ray 2026-11-09. Stronger 18650 Battery Holder (WA6ED PDF, full text, original byline).
- [x] Recommended links received and tested; `recommended_links.py check` confirms none were previously recommended — Ray dropped the Recommended Links section for December only on 2026-12-14. None were submitted or registered. The tool, the template, and the generation guide were not changed. The section returns next month.
- [x] Treasurer's report received and approved — the marked block is typeset and the figures tie. Ray signed off the issue as ready, which covers this section. `approved_for_publication` is true. No ledger spreadsheet is in the repo.
- [ ] This-month and next-month calendars verified — rows are sourced (see `calendar.md`). Not re-checked against soara.org. December board meeting and December exams are left off. The January board meeting is Monday, February 1, 2027, outside these two months, and is not in the printed tables. Winter Field Day at Gilleran Park is Saturday, January 23, 8:00 AM PST until dark. The row notes that SOARA operates Saturday only, and that the official contest period is Sat 8:00 AM to Sun 1:59 PM PST. Times are Pacific only.
- [x] Evergreen club information reviewed against `shared/club-information.md` and set in the same form as the November issue. Not re-checked against soara.org for this draft.

## Editing and Fact Check

- [x] Names and callsigns verified against callook.info on 2026-12-13 where a person is named (see the SOARA Saturday editor notes). One name was not changed: Ed wrote "KO6POE Chris"; the licensee is Jessica R Potts.
- [ ] Dates, times, locations, and contacts verified — the printed rows are sourced, and the items left off are listed above, so this stays unchecked until Ray confirms them. November 21 is printed as Gilleran Park, which is what Ed's recap says. The November issue had announced that Saturday at the Murray Center.
- [ ] Technical claims and regulatory guidance checked — the 18650 article is printed as written. Dimensions, stress estimates, and print settings were not re-tested. Temple Hill wording was already approved and was not rewritten.
- [x] Links tested — no new article links. https://www.soara.org returned HTTP 200 on 2026-12-13. Recommended Links has no URLs.
- [ ] Contributor permissions and credits confirmed — photo credit lines were added from the submissions. Ray should confirm.
- [x] Image captions and credits included. Ed's caption sentences were kept. The battery-box lid had no caption in the email; a close-up line was added and is flagged in his submission. Ray corrected two captions on 2026-12-14. Photo 04, the Greg with the antenna, is Greg WE4BY, not N6PM. Photo 07, the Greg with Mark KO6CZG, is Greg N6PM, not WE4BY. Only those captions were changed. The attendee list and the donut line still say N6PM, which is correct. The image files were not renamed.
- [x] Spelling, grammar, and formatting reviewed. Mechanical date and time formatting in Ed's report is listed in his submission. Wording that might be wrong was not changed.

## Publication

- [x] PDF rendered: `python tools/build_pdf.py issues/2026-12/newsletter.md`
- [x] "In This Issue" list, masthead, captions, tables, and page breaks look right
- [ ] Final proof reviewed by a second person
- [x] Final PDF filename is `Propagator-2026-12.pdf`
- [x] PDF links and images checked
- [x] Newsletter published to website (soara.org, 2026-12-14, Ray K6NOV)
- [x] Announcement email generated: `python tools/build_announcement.py issues/2026-12/newsletter.md` (see `templates/announcement-email.md`). Not sent.
- [x] Newsletter announcement sent (groups.io, 2026-12-14, Ray K6NOV)
- [x] Published PDF archived in `reference/`
- [x] Next issue folder created (issues/2027-01)

Rebuilt 2026-12-15 after the Winter Field Day times were set in Pacific. `tools/compress_pdf.py` stopped at 1,662,869 bytes. A second pass recompressed the fifteen photographs only (JPEG, longest side 880 px, quality 44) and left the masthead logo alone. No text was changed. Final file after Ray dropped the Holiday Party recap and Recommended Links, and signed off the Treasurer's Report: 18 pages, 881,014 bytes. `tools/compress_pdf.py` on this rebuild stopped at 1,662,211 bytes before the photo pass.

## Draft notes (2026-12-14)

### In the issue

- Upcoming events (December 2026 and January 2027), including Winter Field Day
- President's Message, Dale Tyler, W6EDT, full text from his December 13 .docx
- Membership meeting: Monday, January 25, 2027, 6:30 PM, Murray Center, exams at 6:00 PM, plus Greg Unruh, WE4BY's BEACON announcement, verbatim
- SOARA Saturday report, Ed Barnes, WA6ED, November 21, seven photos, December 19 announcement, and the 2027 wish list
- Club news: SOARA Online Auction list for January 2027, from Dale, two columns. Ray dropped a separate Holiday Party recap on 2026-12-14
- No Recommended Links section this month. Ray dropped it for December only on 2026-12-14
- Feature: Temple Hill Activated, approved wording, four photos
- Feature: Ed Barnes, WA6ED, "A Stronger 18650 Battery Holder, Designed from Photos and Calipers," full article, byline "Written by Claude Opus 5.5 | Prompted by Ed, WA6ED | December 2026," four figures
- Treasurer's Report from the Propagator block only, October 1 through November 30, 2026. Ray signed off the issue as ready. `approved_for_publication` is true
- SOARA Information from `shared/club-information.md`

### Not in the issue

- Mark's line "Posted to SOTA, first time this year so got credit!" It is not in the approved Temple Hill wording, and it was not added.
- A callsign for the Alta Loma SSB contact. The approved wording says "a station in Alta Loma" and does not name the station. No callsign is in the source.
- Ron's full ledger workbook, and the CD and checking figures in his email. Only the marked block is printed.
- UTC and EST clock times. Winter Field Day is printed in Pacific only.
- A December board meeting, December license exams, and a board meeting inside January. See `calendar.md`.
- Recommended links were not registered. Nothing was copied to `reference/`. No January issue folder was created.

### Treasurer

Ray signed off the issue as ready, which covers this section. Tie-out is in `submissions/treasurers-report-k0pge.md`. Income, expenses, net, and ending cash close for both years. Beginning cash October 1, 2026, $25,243.07, matches the October issue's September 30 ending cash. `approved_for_publication` is true.
