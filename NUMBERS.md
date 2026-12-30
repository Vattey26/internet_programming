# Week 13 extra: my numbers

Fill in "Before" in Part A, and "After" in Part E.

| What                                                          | How                                                       | Before                                                                       | After |
| ------------------------------------------------------------- | --------------------------------------------------------- | ---------------------------------------------------------------------------- | ----- |
| SQL queries for one `GET /books`                            | `X-Query-Count` header (DevTools, Network, Headers)     | 14                                                                           | 2 |
| Q1 time, plan                                                 | `npm run explain` in `api/`                           | time: 2.40ms<br />plan: SCAN books                                           | time: 0.33ms<br />plan: SEARCH books USING COVERING INDEX books_genre_title (genre=?) |
| Q2 time, plan                                                 | `npm run explain`                                       | time: 2.28ms<br />plan: SCAN books<br />plan: USE TEMP B-TREE FOR ORDER BY   | time: 0.05ms<br />plan: SCAN books USING COVERING INDEX books_title |
| Q3 time, plan                                                 | `npm run explain`                                       | time: 2.60ms<br />plan: SCAN books<br />plan: USE TEMP B-TREE FO ORDER BY    | time: 0.15ms<br />plan: SEARCH books USING COVERING INDEX books_genre_title (genre=?) |
| Q4 time, plan                                                 | `npm run explain`                                       | time: 2.69ms<br />plan: SCAN books                                          | time: 6.88ms<br />plan: SCAN books USING COVERING INDEX books_title |
| Bytes of `GET /books?pageSize=50`                           | `curl`, plus `Accept-Encoding: gzip`                     | plain: 7861                                                                  | plain: 7861<br />gzip: 1352 |
| First download: `index-….js`                               | `npm run build` in `web/` (size and gzip size)        | size: 349.40 kb<br />gzip: 60.14 kb                                          | size: 102.06 kB<br />gzip: 39.35 kB |
| List page: Performance / Accessibility / Best practices / SEO | Lighthouse, Desktop                                       | Performance: 100<br />Accessibility: 80<br />Best Practice: 100<br />SEO: 80 | Performance: 100<br />Accessibility: 100<br />Best Practice: 100<br />SEO: 100 |
| List page: LCP / CLS                                          | Lighthouse, Desktop                                       | LCP: not recorded before<br />CLS: not recorded before                       | LCP: 0.4s<br />CLS: 0.0002 |
| Book page (`/books/1`): the 4 scores                        | Lighthouse, Desktop                                       | Performance: 100<br />Accessibility: 90<br />Best Practice: 100<br />SEO: 92 | Performance: 100<br />Accessibility: 100<br />Best Practice: 100<br />SEO: 100 |

Problems Lighthouse showed on the list page (Part A):

1. LCP request discovery
2. Network depency tree
3. Render blocking request

Problems that only the keyboard test showed (Part E):

1. The first Tab moves to "Skip to main content", and Enter moves into the main content; keyboard focus is visible.
2. The search box and search submission could be reached by keyboard, and submitting "moon" updated the announced result count.
3. On `/books/1`, Tab reached the Student ID field. Entering `1234` showed an accessible alert error, and entering `e20230001` succeeded and reduced the available copy count.
4. The successful reservation displayed a notice with a named "Close" button. The 200% zoom condition still needs to be confirmed manually in the browser before submitting the checkpoint.
