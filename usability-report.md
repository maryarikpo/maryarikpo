[Home](index.md) | [Goals](goals.md) | [Skills](skills.md) | [Projects](projects.md) | [Experience](experience.md) | [Faith & Tech](faith-and-tech.md) | [Reflection](reflection.md) | [Usability Report](usability-report.md) | [Contact](contact.md)

# Usability Testing and Design Enhancements Report

*Professional Growth Portfolio · IT 497 · November 2026*

## Summary

I tested my portfolio with two real users and with automated checks for links, phone layout, and accessibility. My testers found the layout clear and every link working. The automated checks found issues they could not see, mainly low color contrast for some readers and long pages that were hard to move through. I fixed every issue found, and the portfolio now passes the accessibility audit on all pages, works on phone and desktop screens, and includes video and visual content.

## 1. How I tested

### User testing

| Tester | Tasks | Result |
|---|---|---|
| Victor | Find my résumé, open a project, explain my three guiding principles, and click through every page | Completed all tasks. No complaints about the setup or layout. All links worked. |
| Elsie | Same tasks | Completed all tasks. No complaints about the setup or layout. All links worked. |

Both testers moved through the site without getting lost, found the résumé easily, and could name my three principles after reading. This told me the basic structure and navigation were already working.

### Automated and technical checks

Because users do not always notice problems like low contrast or how a page behaves on a small screen, I also ran technical checks on all 10 pages:

- **Link check:** every link between pages, every section link, and every file (résumé and proposal PDFs, mental map image).
- **Phone and desktop layout:** each page at a phone width (375 pixels) and a desktop width (1280 pixels), checking that nothing runs off the screen.
- **Accessibility audit:** axe-core, a standard accessibility testing tool, checking color contrast, image descriptions, heading order, and other WCAG guidelines.

## 2. Issues found

| # | Issue | Found by | Who it affects |
|---|---|---|---|
| 1 | Green headings and grey footer text had low color contrast (below the WCAG AA standard) | Accessibility audit | Readers with low vision, or anyone reading on a phone in bright light |
| 2 | The top menu was a plain line of links separated by bars, with small tap targets | Phone layout check | Phone users |
| 3 | Wide tables could squeeze or stretch the page on small screens | Phone layout check | Phone users |
| 4 | The Faith & Tech and Projects pages were long, with no way to jump to a section | My own review while testing | Everyone, especially employers skimming |
| 5 | Faith & Tech materials were grouped under themes that did not match my three principles | My portfolio review | Readers trying to follow my principles |
| 6 | No video or multimedia showing my technical work | My own review | Employers who want proof of skills |
| 7 | Certificates were listed without links, and my GitHub link needed manual editing | Link check | Employers verifying my credentials |
| 8 | The Goals page had an empty "Progress updates" section | My own review | Instructor and employers |
| 9 | Link text included an emoji, which screen readers read aloud as "page facing up" | Accessibility review | Screen reader users |

## 3. Design enhancements made

**Navigation**
- Turned the top menu on every page into a row of clear buttons that wrap neatly on phones and are easy to tap.
- Added a "Reflection" page to the menu.
- Added "Jump to" menus on the Projects and Faith & Tech pages, plus "Back to" links after each section.
- Added a footer on every page with "Back to top," "Home," and a direct résumé download.

**Multimedia**
- Embedded my Linux server demonstration video on the Projects page, with a backup link in case it does not load.
- Added my mental map as a scalable image on the Reflection page.
- Labeled downloads with their file type and length, such as "PDF, 10 pages," so users know what they are opening.

**Device responsiveness**
- Made images and diagrams shrink to fit any screen.
- Made wide tables scroll sideways inside their own box on phones, so the page itself never stretches.
- Made the embedded video resize to keep its shape on any screen.
- Set slightly larger text and table spacing on phones.

**Accessibility**
- Darkened heading, quote, and footer colors to pass WCAG AA contrast.
- Added a clear, high-contrast outline when moving through links with a keyboard.
- Wrote descriptive alt text for the mental map, and built the image with a title and description for screen readers.
- Removed emojis from link text and used clear link names, such as "Download my résumé (PDF, 1 page)."
- Set the site language to English so screen readers pronounce text correctly.

**Content and cohesion**
- Regrouped my spiritual materials under my three principles: Integrity, Faith and Trust in the Lord, and Service.
- Added missing materials: Proverbs 3:5–6, 3 Nephi 13:19–22, "Hear Him," Hymn 1005, and my Golden Rule reflection.
- Filled in the Goals progress table.
- Linked all four LinkedIn Learning certificates, and made my GitHub profile link fill in automatically.

## 4. Results

| Check | Before | After |
|---|---|---|
| Accessibility audit (axe-core) | Contrast failures on every page | No issues on any page |
| Broken links | Manual GitHub link needed fixing | 0 broken links |
| Phone layout | Plain text menu, tables could stretch the page | No page runs off the screen; menu buttons wrap |
| Multimedia | Text and PDFs only | Embedded video, mental map image, labeled downloads |
| Section navigation | None on long pages | Jump menus and back links |

## 5. Impact and what I learned

These changes make my portfolio easier to use for everyone, not just people like my testers. Victor and Elsie found no problems, but the accessibility audit showed that some readers would have struggled with low-contrast text. That taught me that usability testing needs both real users and objective checks, because people tend to notice only what affects them.

Accessibility also connects to my guiding principle of service. Matthew 25:40 reminds me to care for "the least of these." Making sure someone with low vision or a small phone can read my work is a small way to practice that. I will keep testing and improving the portfolio as I add my capstone project, treating it as a living document.
