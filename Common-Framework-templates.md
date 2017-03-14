* [List of `itemType` options](http://aurimasv.github.io/z2csl/typeMap.xml)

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