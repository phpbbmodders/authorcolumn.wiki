## The column does not show

- **Check the style.** Only prosilver and styles based on it get the column. A child style with its own `viewforum_body.html` or `search_results.html` keeps its own page. See [[Styles and customising]].
- **Check the screen width.** The column is hidden on screens 950px wide or narrower, including phones and small browser windows.
- **Check the page.** The column is in forum topic lists and topic search results, including **Active topics** and **Unanswered topics**. Search results shown as posts, and the forum list on the board index, have no column.
- **Purge the cache** (**ACP → General → Purge the cache**) after enabling the extension or changing styles.

## Usernames are cut off

Usernames longer than the column end in "…". Make the column wider: see *Changing the column's width* in [[Styles and customising]].

## Changes made to prosilver's pages do not show

Author Column uses its own copies of prosilver's `viewforum_body.html` and `search_results.html`, so changes made by editing those files in `styles/prosilver/template/` do not show while it is enabled. Put the changes in a child style's own copy of the page instead (which then keeps its own page, without the column; see [[Styles and customising]]), or make them through template events.

Extensions that add to these pages through template events are not affected.

## A phpBB update changed these pages

The copies match prosilver's pages in phpBB 3.3.19 and the phpBB 4.0 development version they were built from. When a phpBB release changes prosilver's `viewforum_body.html` or `search_results.html`, update Author Column to get matching copies.
