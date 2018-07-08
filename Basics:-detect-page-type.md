Note: Haven't tested, but [advised](https://github.com/zotero/translators/pull/1689#discussion_r200818430) to use `.includes()` before `indexOf()` from now on

***

When looking for a single string (e.g., "/article/"), for [efficiency](https://jsperf.com/exec-vs-match-vs-test-vs-search/5), prefer `indexOf()` > `search()`/`test()` (50% slower) > `match()` (60% slower). The former returns true/false instead of results.

When looking for multiple strings (e.g., `/\/(news|sports|entertainment)\//`), `test()` is more efficient than multiple `indexOf()`s.
* `test()` > `indexOf()` (15% slower) > `match()` (50% slower)
* [Two strings](https://jsperf.com/zotero2/1), [three strings](https://jsperf.com/zotero/1)

> When you want to know whether a pattern is found and also its index in a string use search() (if you only want to know it exists, use the similar test() method on the RegExp prototype, which returns a boolean); for more information (but slower execution) use match() (similar to the regular expression exec() method).
https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String/search

***

## Common detect types

```js
function detectWeb(doc, url) {
	if (/\d{4}\/\d{2}\/\d{2}\//.test(url)) {
		return "blogPost";
	} else if (/search\?q=|polygon\.com\/?($|news|reviews|features|guides|videos|movies|tv|comics|podcasts)\/?/.test(url) || getSearchResults(doc, true)) {
		return "multiple";
	} else return null;
}

function detectWeb(doc, url) {
	if (/-\d{4,}$/.test(url)) {
		return "blogPost";
	} else if (getSearchResults(doc, true)) {
		return "multiple";
	}
}

function detectWeb(doc, url) {
	if (doc.querySelector('h1.headline')) {
		return "blogPost";
	} else if (getSearchResults(doc, true)) {
		return "multiple";
	}
}

function detectWeb(doc, url) {
	var isBlogPost = ZU.xpath(doc,'//*[@id="main"]/article');
	if (isBlogPost && isBlogPost.length) {
		return "blogPost";
	} else if (getSearchResults(doc, true)) {
		return "multiple";
	} else {
		Z.debug('Neither blog post nor multiple');
	}
}

```