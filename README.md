# Blog

Live at https://uiialnobbrde.github.io

## Publish a post

1. Create a file named `YYYY-MM-DD-title.md` in `essays/_posts/` or `book-reviews/_posts/`.
2. Start it with a header.

   Essay:

   ```
   ---
   title: "My title"
   ---
   ```

   Book review (`rating` is optional):

   ```
   ---
   title: "Book title"
   book_author: "Author Name"
   rating: 4
   ---
   ```

3. Write below the header, then publish:

   ```
   git add .
   git commit -m "New post"
   git push
   ```

A post dated in the future stays hidden, and does not appear by itself when
that date arrives: the site only rebuilds when you push.
