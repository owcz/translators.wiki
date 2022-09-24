* [List of `itemType` options](http://aurimasv.github.io/z2csl/typeMap.xml) (also see [aliases in documentation](https://www.zotero.org/support/dev/citation_styles/csl_0.8.1_syntax#item_types))
* See also [Common code blocks](https://github.com/zuphilip/translators/wiki/Common-code-blocks-for-translators) for non-FW translators
* [Zotero.Utilities](https://www.zotero.org/support/dev/translators/functions) and [search](https://github.com/zotero/zotero/search?q=) for function in the repo


## Examples
* WordPress API: RPS https://github.com/zotero/translators/pull/1697
* Parse JSON-LD: Eurogamer https://github.com/zotero/translators/pull/1696, Artforum https://github.com/zotero/translators/pull/1271

## Dates

* `03/02/16 10:35 am` => `2017-03-02, 10:35 pm`
```js
...Xpath('//span[@class="date-meta"]').text().replace(/(\d{2})\/(\d{2})\/(\d{2})/, "20$3-$1-$2,"), 
// put a comma between the ymd date and time or else Zotero will only detect the time
```

## Authors

* Wipe authors and try again (when working with Embedded Metadata)
```js
	item.creators = []; // reset bad author metadata
	var authorMetadata = doc.querySelectorAll('a[rel="author"]');
	for (var author of authorMetadata) {
		item.creators.push(ZU.cleanAuthor(author.text, "author"));
	}
```

* or single author
```js
	var authorMetadata = doc.querySelector('a.post-author__name');
	if (authorMetadata) {
		item.creators.push(ZU.cleanAuthor(authorMetadata.text, "author"));
	}
```

* Change "ARTnews, The Editors of" (double-field) to "The Editors of ARTnews" (single-field author)
```js
	if (item.creators[0].lastName == "ARTnews") {
		delete item.creators[0].firstName;                    // remove the firstName param
		item.creators[0].lastName = "The Editors of ARTnews"; // write the desired name to lastName
		item.creators[0].fieldMode = 1;                       // change to single-field mode
	}
```

* When some pages of a site do not put the author byline in the same place, detect when the `creators` field is empty, and point to second-rate (backup) author metadata
```js
	if (typeof item.creators !== 'undefined' && item.creators.length == 0) {
		var authorMetadata = Zotero.Utilities.xpath(doc, '//meta[@property="author"]/@content');
                    // Note that "ZU.xpath" needs to be written out as "Zotero.Utilities.xpath" in FW
		item.creators.push(Zotero.Utilities.cleanAuthor(authorMetadata[0]["value"], "author"));
	}
```

* Manually separate authors only separated by a comma and space
```js
	for (var author of authorMetadata[1].split(", ") ) {
		newItem.creators.push(ZU.cleanAuthor(author, "author"));
	}
```

* Remove prefix at the start of manual text
```js
	authorMetadata[1] = authorMetadata[1].replace("Notice complétée par ","");
```

## Titles

* Convert title to title case
```js
// Process title
item.title = Zotero.Utilities.capitalizeTitle(item.title.toLowerCase(),true);
```

* Convert title/tags to proper capitalization when the site outputs all caps
```js
if (item.title == item.title.toUpperCase())
		item.title = ZU.capitalizeTitle(item.title, true);
var allcaps = true;
for (i=0; i < item.tags.length; i++) {
	if (item.tags[i] != item.tags[i].toUpperCase())
		allcaps = false;
		break;
}
if (allcaps) {
	for (i=0; i < item.tags.length; i++) {
		item.tags[i] = ZU.capitalizeTitle(item.tags[i], true);
	}
}
```

## Attachments

* When your link to a PDF is actually an HTML page that needs to be scraped to get an authenticated PDF URL
```js
if (pdfurl) {
	ZU.processDocuments(pdfurl, 
		function(pdfDoc) {
			authenticatedPDFURL = pdfDoc.getElementById('archivePDF').src;
			if (authenticatedPDFURL) {
				item.attachments.push({
					title: "NYTimes Archive PDF",
					mimeType: 'application/pdf',
					url: authenticatedPDFURL
				});
			} else {
				Z.debug("Could not find authenticated PDF URL");
				item.complete();
			}
		},
		function() {
			Z.debug("PDF retrieved: "+authenticatedPDFURL);
			item.complete();
		}
	);
} else {
	Z.debug("Not attempting PDF retrieval");
	item.complete();
}
```


## Tags

* If tag is lower case, convert to title case
```js
		if (item.tags) {											// convert tags from lower to title case
			for (let tag in item.tags) {							// need "in" for easier write to index
				if (item.tags[tag] == item.tags[tag].toLowerCase()) {
					item.tags[tag] = item.tags[tag].replace(/\b\w/g, l => l.toUpperCase());
				}
			}
		}
```


## General XPath

* When you only want to catch the first instance of the Xpath (for instance, when a page has infinite scroll or repeated instances)—note the `(...)[1]` format:
```css
'(//h3/a[@rel="author"])[1]'
```

* For all divs with the class `field-name-title-field`, even when other class elements sometimes appear with it
```css
'//div[contains(concat(" ", normalize-space(@class), " "), " field-name-title-field ")]/div/div/a'
```

* If a specific XPath exists (in this case, to `Subhead`), use its metadata to fill some more fields
```javascript
// for book reviews: pull reviewedAuthor and tag with book title
var subheadExists = Zotero.Utilities.xpath(doc, '//div[@class="PubText"]//div[@class="Subhead"]')
if (Object.keys(subheadExists).length == 1) { // test whether previous XPath was positive
	subheadExists = subheadExists[0]["innerText"];
	var reviewedAuthor = Zotero.Utilities.xpath(doc, '//div[@class="Subhead"]')[0]["innerText"].replace(/.*\sby\s(.*)/,'$1');
		// Note that "ZU.xpath" needs to be written out as "Zotero.Utilities.xpath" in FW
	item.creators.push(Zotero.Utilities.cleanAuthor(reviewedAuthor, "reviewedAuthor"));
	item.tags[0] = Zotero.Utilities.xpath(doc, '//div[@class="Subhead"]')[0]["innerText"].replace(/(.*),\sby\s.*/,'$1');
}
```

* Replace a field when it incorrectly stores an object instead of a string
```js
if (typeof item.abstractNote == "object") { // fix site bug in reviews' descriptions
	item.abstractNote = Zotero.Utilities.xpath(doc, '//meta[@name="description"]/@content')[0]["value"];
            // Note that "ZU.xpath" needs to be written out as "Zotero.Utilities.xpath" in FW
}
```