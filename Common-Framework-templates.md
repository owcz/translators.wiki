* [List of `itemType` options](http://aurimasv.github.io/z2csl/typeMap.xml) (also see [aliases in documentation](https://www.zotero.org/support/dev/citation_styles/csl_0.8.1_syntax#item_types))

## General XPath

* When you only want to catch the first instance of the Xpath (for instance, when a page has infinite scroll or repeated instances)—note the `(...)[1]` format:
```js
'(//h3/a[@rel="author"])[1]'
```

* For all divs with the class `field-name-title-field`, even when other class elements sometimes appear with it
```js
'//div[contains(concat(" ", normalize-space(@class), " "), " field-name-title-field ")]/div/div/a'
```

## Dates

* `03/02/16 10:35 am` => `2017-03-02, 10:35 pm`
```js
FW.Xpath('//span[@class="date-meta"]').text().replace(/(\d{2})\/(\d{2})\/(\d{2})/, "20$3-$1-$2,"), 
// put a comma between the ymd date and time or else Zotero will only detect the time
```

## Hooks

* Change "ARTnews, The Editors of" (double-field) to "The Editors of ARTnews" (single-field author)
```js
hooks : { "scraperDone": function  (item,doc,url) {
	if (item.creators[0].lastName == "ARTnews") {
		delete item.creators[0].firstName;                    // remove the firstName param
		item.creators[0].lastName = "The Editors of ARTnews"; // write the desired name to lastName
		item.creators[0].fieldMode = 1;                       // change to single-field mode
	}
}}
```

* When some pages of a site do not put the author byline in the same place, detect when the `creators` field is empty, and point to second-rate (backup) author metadata
```js
hooks : { "scraperDone": function  (item,doc, url) {
	if (typeof item.creators !== 'undefined' && item.creators.length == 0) {
		var authorMetadata = Zotero.Utilities.xpath(doc, '//meta[@property="author"]/@content');
                    // Note that "ZU.xpath" needs to be written out as "Zotero.Utilities.xpath" in FW
		item.creators.push(Zotero.Utilities.cleanAuthor(authorMetadata[0]["value"], "author"));
	}
}}
```

* If a specific XPath exists (in this case, to `Subhead`), use its metadata to fill some more fields
```javascript
hooks : { "scraperDone": function  (item,doc,url) {
	// for book reviews: pull reviewedAuthor and tag with book title
	var subheadExists = Zotero.Utilities.xpath(doc, '//div[@class="PubText"]//div[@class="Subhead"]')
	if (Object.keys(subheadExists).length == 1) { // test whether previous XPath was positive
		subheadExists = subheadExists[0]["innerText"];
		var reviewedAuthor = Zotero.Utilities.xpath(doc, '//div[@class="Subhead"]')[0]["innerText"].replace(/.*\sby\s(.*)/,'$1');
			// Note that "ZU.xpath" needs to be written out as "Zotero.Utilities.xpath" in FW
		item.creators.push(Zotero.Utilities.cleanAuthor(reviewedAuthor, "reviewedAuthor"));
		item.tags[0] = Zotero.Utilities.xpath(doc, '//div[@class="Subhead"]')[0]["innerText"].replace(/(.*),\sby\s.*/,'$1');
	}
}}
```

* Replace a field when it incorrectly stores an object instead of a string
```js
hooks : { "scraperDone": function  (item,doc,url) {
	if (typeof item.abstractNote == "object") { // fix site bug in reviews' descriptions
		item.abstractNote = Zotero.Utilities.xpath(doc, '//meta[@name="description"]/@content')[0]["value"];
            // Note that "ZU.xpath" needs to be written out as "Zotero.Utilities.xpath" in FW
	}
}}
```

* Convert title to title case
```js
hooks : { "scraperDone": function  (item,doc,url) {
	// convert reviewed book from all caps to title case
	item.title = function(item.title){ // modified from http://stackoverflow.com/a/4171093/879266
	    glue = ['of', 'for', 'and', 'by'];
	    return str.toLowerCase().replace(/(\w)(\w*)/g, function(_, i, r){
	        var j = i.toUpperCase() + (r != null ? r : "");
	        return (glue.indexOf(j.toLowerCase())<0)?j:j.toLowerCase();
	    });
	};
}}
});
```