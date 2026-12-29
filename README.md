# Chophel Drukpa

Personal and professional website of Chophel, covering education, teaching resources, Bhutanese history and culture, and community activities.

**Live site:** https://chophelchophel.github.io/

## What is in this repository

| Path | Contents |
| --- | --- |
| `index.html` | The whole website: page, styles and script |
| `downloads.html` | Sends old links to the Teaching Resources section |
| `assets/images/` | Photos shown in the gallery |
| `documents/bhutan-history/` | Bhutan history and civics questions, tests and exam paper |
| `documents/world-history/` | World history questions and tests |
| `documents/project-work/` | Presentations on assessment and project work |
| `documents/nyendro-practice/` | Prayer and practice guides |
| `documents/community/` | Community association policy (not listed on the site) |

## Downloads

The 34 teaching and practice documents can be downloaded from the [Teaching Resources](https://chophelchophel.github.io/#resources) section of the site, which has a topic search and class filter, or from the links below.

### Bhutan History and Civics

| Resource | Class | File |
| --- | --- | --- |
| Chapter One: early beliefs, Bon and Buddhism | – | [Word](documents/bhutan-history/chapter-1-early-religions-revision.docx) |
| Chapter One: Guru Rinpoche's visits, with answers | 8 | [Word](documents/bhutan-history/class-8-chapter-1-guru-rinpoche-revision.docx) |
| Chapter Two: Zhabdrung Ngawang Namgyal | 8 | [Word](documents/bhutan-history/class-8-chapter-2-zhabdrung-revision.docx) |
| Chapter Three: Dzongs of Bhutan | – | [Word](documents/bhutan-history/chapter-3-dzongs-revision.docx) |
| Chapter Three: Dzongs of Bhutan, class test | – | [PDF](documents/bhutan-history/chapter-3-dzongs-class-test.pdf) |
| Chapter Four: Jigme Namgyal | 8 | [Word](documents/bhutan-history/class-8-chapter-4-jigme-namgyal-revision.docx) |
| Chapter Four: Jigme Namgyal, class test | 8 | [Word](documents/bhutan-history/class-8-chapter-4-jigme-namgyal-class-test.docx) |
| Last chapter: good citizenship | – | [Word](documents/bhutan-history/last-chapter-good-citizenship-revision.docx) |
| CE 2024 question paper | 8 | [Word](documents/bhutan-history/class-8-ce-2024-question-paper.docx) |
| Chapter Four: Bhutan and British India | – | [Word](documents/bhutan-history/chapter-4-bhutan-and-british-india.docx) |
| Chapter Five: Gongsa Ugyen Wangchuck | 9 | [Word](documents/bhutan-history/class-9-chapter-5-ugyen-wangchuck.docx) |
| Chapter One: the Fourth Druk Gyalpo, Jigme Singye Wangchuck | – | [Word](documents/bhutan-history/chapter-1-fourth-druk-gyalpo.docx) |
| Chapter Two: the Fifth Druk Gyalpo, Jigme Khesar Namgyel Wangchuck | – | [Word](documents/bhutan-history/chapter-2-fifth-druk-gyalpo.docx) |
| Chapter Two: reforms of the Druk Gyalpo | 10 | [Word](documents/bhutan-history/class-10-chapter-2-reforms-revision.docx) |
| Chapter Three: law and the legacy of Zhabdrung, class test | 10 | [Word](documents/bhutan-history/class-10-chapter-3-zhabdrung-legacy-class-test.docx) |
| Chapter Five: the Constitution of Bhutan | 10 | [Word](documents/bhutan-history/class-10-chapter-5-constitution-revision.docx) |
| Chapter Five: heritage, environment and monarchy, written questions | 10 | [Word](documents/bhutan-history/class-10-chapter-5-heritage-and-monarchy-questions.docx) |
| Chapter Six: civil society | 10 | [Word](documents/bhutan-history/class-10-chapter-6-civil-society.docx) |
| State and government, class test | 10 | [Word](documents/bhutan-history/class-10-state-and-government-class-test.docx) |

### World History

| Resource | Class | File |
| --- | --- | --- |
| Chapter One: sources and writing history | – | [Word](documents/world-history/chapter-1-writing-history-revision.docx) |
| Chapter One: sources and writing history, class test | – | [PDF](documents/world-history/chapter-1-writing-history-class-test.pdf) |
| Chapter Two: the Stone Age | – | [Word](documents/world-history/chapter-2-stone-age-revision.docx) |
| Chapter Three: forms of government, with answers | 8 | [Word](documents/world-history/class-8-chapter-3-forms-of-government.docx) |
| Last chapter: world religions | 8 | [Word](documents/world-history/class-8-last-chapter-world-religions.docx) |
| Indus Valley Civilization | 10 | [Word](documents/world-history/class-10-indus-valley-civilization.docx) |
| Historiography and oral history | 10 | [Word](documents/world-history/class-10-historiography-revision.docx) |

### Project Work and Assessment

| Resource | Class | File |
| --- | --- | --- |
| Assessment in History, Classes VII to X | – | [PowerPoint](documents/project-work/history-assessment.pptx) |
| Research project work | – | [PowerPoint](documents/project-work/research-project.pptx) |
| Planning and recording oral history | – | [PowerPoint](documents/project-work/oral-history.pptx) |
| Historical memoir and History Day | – | [PowerPoint](documents/project-work/historical-memoir-and-history-day.pptx) |
| History museum | – | [PowerPoint](documents/project-work/history-museum.pptx) |

### Nyendro Practice

| Resource | Class | File |
| --- | --- | --- |
| Explanation on Northern Treasure Preliminary Practice | – | [PDF](documents/nyendro-practice/northern-treasure-preliminary-practice.pdf) |
| Order of practice: first day and morning prayer | – | [PDF](documents/nyendro-practice/starting-and-morning-prayer-order.pdf) |
| Order of practice: Chak and Chapdro | – | [PDF](documents/nyendro-practice/chak-and-chapdro-order.pdf) |

## Adding a new document

1. Upload the file to the matching folder in `documents/`. Use lowercase letters and hyphens in the name, for example `class-9-chapter-6-revision.docx`.
2. In `index.html`, find the matching group under `<!-- RESOURCES -->`, copy an existing `<li>...</li>` block, and change the title, details and file path.
3. Add a row to the matching table in this README.
4. Commit to `main`. GitHub Pages updates the site within a few minutes.

This repository is public, so anything uploaded can be seen by anyone. Do not upload ID documents, student records or private phone numbers. Keep such files in a `private/` folder on your computer: git ignores it, so it is never published.

## Viewing the site on your computer

Download the repository and open `index.html` in a browser.
