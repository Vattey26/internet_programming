# Week 13 extra: explain it

2 to 4 sentences each.

1. `GET /books` sent 14 queries before B1 and 2 after. What is the N+1 problem? What happens to the number of
   queries when `pageSize` goes from 12 to 50, before and after your fix?
   The N+1 problem is when the server runs one query for the main result and then one additional query for every related item. Before the JOIN, pageSize 12 used 14 queries and pageSize 50 would use 52 queries: 1 count query, 1 page query, and 1 author query per book. After B1, the JOIN returns the author with the books in one query, so both 12 and 50 books use only 2 queries.

2. Q4 (`title LIKE '%moon%'`) did not get much faster with your indexes. Why not? And why not simply add an
   index on every column?
   A normal B-tree index cannot efficiently help `LIKE '%moon%'` because the wildcard at the start means SQLite cannot jump to a matching prefix. It must scan the indexed or table data, even though the covering index avoids reading table columns. Adding an index to every column wastes disk and memory and slows inserts and updates, so indexes should be added only for query patterns that use them.

3. `/genres` has `public, max-age=86400`, `/books` has `no-cache` and `/reservations` has `private, no-store`.
   Explain each choice in one sentence. What could go wrong if `/reservations` had `max-age=86400`?
   `/genres` is public and cached for 86400 seconds because the genre list changes rarely. `/books` is public but uses `no-cache` because the available list or book inventory can change and must be validated before reuse. `/reservations` is private and `no-store` because reservation data belongs to a specific student. If it used `max-age=86400`, a browser or cache could expose or reuse another student's reservation information after a later session or account change.

4. In the starter, Lighthouse did not complain about the search box (D4), and it never noticed the card that
   only worked with a mouse (D6). Why can a tool miss these? Name one more check that only a person can do.
   Automated tools can check markup and contrast, but they cannot fully judge whether a placeholder provides a good visible label or whether a clickable card has meaningful keyboard behavior. Lighthouse can accept a placeholder as a field name and does not understand that a `<div>` lacks native link semantics. A person should also test with a real screen reader to judge announcement order, error clarity, and focus movement.

5. Why does a single-page app need code to move the focus after a click on a link (D10), when a normal
   website with one HTML file per page does not?
   A normal website loads a new HTML document, so the browser naturally resets focus and starts the new page reading from the top. A single-page app replaces only part of the DOM with JavaScript, leaving focus on a possibly removed link and keeping the old document title. The router therefore updates the title and uses `nextTick(focusMainHeading)` to move keyboard focus to the new page heading.
