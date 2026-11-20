## Which styles get the column

phpBB has no template event where a column could be added to the topic list, so Author Column ships its own copies of prosilver's `viewforum_body.html` and `search_results.html`, one set for phpBB 3.3 and one for 4.0, and uses them in place of prosilver's.

- **prosilver** gets the column.
- **A style based on prosilver** (its parent, or its parent's parent, is prosilver) gets the column, as long as no style in that chain ships its own copy of the page.
- **A child style with its own `viewforum_body.html` or `search_results.html`** keeps its own page, without the column. The check is made for each page, so a style with its own `viewforum_body.html` but not `search_results.html` still gets the column in search results.
- **A style not based on prosilver** keeps its own pages.

Every template event in prosilver's pages is still in the copies, so other extensions that add to the topic list through events keep working.

## Adding the column to a child style's own page

If your child style has its own `viewforum_body.html` or `search_results.html`, add the column to it by hand. The extension's own copies, in `styles/prosilver/template/phpbb33/` (or `phpbb40/`), show each change: search them for `author-column` and `<dd class="author">`.

1. Add `author-column` to the `class` of the heading row's `<ul class="topiclist">` and of the topic rows' `<ul class="topiclist topics">`.
2. Add `<dd class="author">{L_AUTHOR}</dd>` before the heading row's `<dd class="posts">`.
3. Add the author cell before each topic row's `<dd class="posts">`, with `topicrow` in `viewforum_body.html` and `searchresults` in `search_results.html`:

   ```html
   <dd class="author"><span><dfn>{L_AUTHOR} </dfn>{topicrow.TOPIC_AUTHOR_FULL}</span></dd>
   ```

The extension's stylesheet loads on these pages only from its own copies, so also add `{% INCLUDECSS '@phpbbmodders_authorcolumn/authorcolumn.css' %}` to the top of your page (on phpBB 4.0, add `authorcolumn_40.css` after it too).

## Changing the column's width

The column is 150px wide on phpBB 3.3 and 190px on phpBB 4.0, whose topic list uses larger text. Usernames too long for it end in "…".

To change it, set `--authorcolumn-width` in your style's own stylesheet, so extension updates keep the change. Use `html:root` as the selector:

```css
html:root {
	--authorcolumn-width: 170px;
}
```

A plain `:root` there has no effect: the extension's stylesheet loads after the style's and sets the same variable, so it wins. `html:root` is a stronger selector and wins whatever the order.

## Narrow screens

The column is hidden on screens 950px wide or narrower, so the topic titles keep their room. Down to prosilver's phone layout, the "by" line under each topic title still names the author.
