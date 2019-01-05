The easiest way to look for the Wikipedia page for a missing item is to search within the Wikipedia website. If you are using an older Wikipedia dump, however, there may be changes to the page titles. In this case, you can search the all_headers.txt file that is created by prep-text.sh. For example, to search for Angelina Jolie:

```bash
grep "Angelina Jolie" all_headers.txt
```

This prints:
```
/Users/morton/work/wikisim/wikitext/DL/wiki_36:<doc id="5792809" url="http://en.wikipedia.org/wiki?curid=5792809" title="Angelina Jolie">
/Users/morton/work/wikisim/wikitext/GU/wiki_18:<doc id="31872334" url="http://en.wikipedia.org/wiki?curid=31872334" title="White Marc Bouwer dress of Angelina Jolie">
/Users/morton/work/wikisim/wikitext/HO/wiki_27:<doc id="39553340" url="http://en.wikipedia.org/wiki?curid=39553340" title="Angelina Jolie filmography">
/Users/morton/work/wikisim/wikitext/HU/wiki_38:<doc id="41910357" url="http://en.wikipedia.org/wiki?curid=41910357" title="List of awards and nominations received by Angelina Jolie">
```

The first page has exactly the title we were looking for, so that's probably correct. The first part of the line shows the file in the extracted Wikipedia dump with the text for that page. To look at the page to make sure it's right:

```bash
less /Users/morton/work/wikisim/wikitext/DL/wiki_36
```

This opens the file in the viewer program "less". Type "/", then "Angelina Jolie" and return. This will search for occurrences of Angelina Jolie in the file. Press "n" to see the next match. You should see the article text below the document header, indicated by the `<doc id=...` tag. Make sure it's the correct text for that item.

In some cases, you may need to experiment with different search terms to find the correct page in all_headers.txt. Again, this is much easier to do on the Wikipedia website, but using grep to search the dump is sometimes necessary if you're using an older version of Wikipedia, and there are differences in the titles used for your items in the old and new versions.
