# PBL-III Report: First-Year Guide (Static Website)

## Task 1: Web problem
- **Problem:** New B.Tech students do not have one place that explains campus places, study resources and who to ask for help.
- **Audience:** First-semester B.Tech students.
- **Information needed:** Where facilities are, what to study with, who to contact.
- **Purpose:** Help a new student settle in during the first week.
- **Pages:** Home, Campus Facilities, Study & Support, Contact.

## Task 2: Structure plan
```
            HOME
     /       |        \
FACILITIES  STUDY &    CONTACT
            SUPPORT
```
| Item | Plan |
|---|---|
| Navigation | Same top menu on all 4 pages; current page highlighted |
| Content | Checklist, facilities table, resource links, weekly routine, contact table |
| Images | One campus map (SVG) used on Home and Facilities to show where places are |
| Links | Internal menu links, 3 external learning sites, mailto and tel links |
| Layout | Header + centred 960px main column + footer; grid cards and tables |
| Design | Navy and maroon (college-logo colours), Georgia headings, Segoe UI body |

## Tasks 3 to 6: What was used
- **HTML:** doctype, `lang`, `meta viewport`, `header`, `nav`, `main`, `section`, `footer`, `h1` to `h3`, `p`, `ul`, `ol`, `table`, `figure`, `img` with `alt`, `a`.
- **CSS (style.css, linked in every page):** fonts, text alignment, margins, padding, borders, backgrounds, nav styling with hover and current page, CSS grid layout, image presentation, one media query for mobile.
- **Navigation:** 4 links on every page plus Back to Home in footer.
- **Images and links:** map image has a purpose (orientation); external links open in new tab with `rel="noopener"`.

## Task 7: Test checklist (tick after you check in browser)
| Area | Check | Result |
|---|---|---|
| Content | Information correct, headings clear | [ ] |
| Navigation | All menu links work; every page returns to Home | [ ] |
| Design | Text readable, spacing consistent, image positioned well | [ ] |
| Technical | Pages open, style.css loads, images load | [ ] |
| Mobile | Resize window narrow: layout stacks | [ ] |

## Task 8: Improvement after feedback
Fill this with your real faculty or peer feedback. Example flow:
Initial version (menu had no current-page marker) → Peer feedback ("I can't tell which page I'm on") → Improved: added `aria-current` and yellow underline → Final version.

## Task 9: Reflection (edit into your own words)
1. **Problem:** New students lack one clear guide to campus and study help.
2. **Audience:** First-year B.Tech students.
3. **Layout:** Simple top menu and single column so it reads well on phones and is easy to find things.
4. **HTML used:** semantic tags, headings, lists, tables, images, links.
5. **CSS used:** fonts, spacing, borders, backgrounds, grid, nav styling, media query.
6. **Challenge:** Keeping the same menu and style on all pages.
7. **Improvement:** (write your feedback-based change)
8. **Learned:** Planning first makes coding faster; CSS in one file keeps design consistent.
