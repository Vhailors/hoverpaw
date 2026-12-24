# Hoverpaw

A browser extension and desktop app for people who build websites. Point at any element, ask out loud, and see its code and how it changed. Made by [Raijuna](https://www.raijuna.com).

Hoverpaw is in development and can't be installed yet. The buddy's code will be published here with the first release; until then this page holds the method and results of our own tests.

Proposed prices a month, VAT included, as of December 24, 2026: Free $0 with your own Claude key, Pro $20, Max $100.

Website and waitlist: [hoverpaw.com](https://hoverpaw.com)

## Test: finding the code behind an element

December 24, 2026. From an element's words alone, Hoverpaw's search named the right line for 303 of 467 elements on our own website.

| Result                                   | Elements | Share |
| ---------------------------------------- | -------- | ----- |
| One line, and the right one              | 303      | 65%   |
| Several lines fit, so it asks you to pick | 111      | 24%   |
| Nothing found                            | 23       | 5%    |
| One line, but the wrong one              | 30       | 6%    |

**Method.** We opened the 12 public pages of hoverpaw.com in Chromium and took every visible heading, paragraph, list item, link, button and table cell with words of its own. For each one we gave the first 80 characters to the search in our companion, the part that runs in your repository, on the same version of the code the site was running. No AI model took part. Afterwards we checked each single-line answer against the page's own files.

**What went wrong.** Most of the 30 wrong answers have one cause: the same words also appear elsewhere as a heading, and the search preferred that form. Twelve were links in the docs' own menu.

**What we changed.** The same day we stopped the search from preferring headings and told it to leave test files out. On the same 467 elements it then named the right line for 348, asked for 96, found nothing for 21 and named a wrong line for 2.

**Limits.** One site is a small sample, and it's our own. A site with more repeated labels would score lower. On Vite and React sites, Hoverpaw's plugin writes the file and line on each element, so nothing has to be searched for; this test did not measure that.
