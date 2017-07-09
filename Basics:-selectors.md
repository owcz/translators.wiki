https://github.com/zotero/translators/issues/1277
https://www.w3schools.com/cssref/css_selectors.asp

```js
function attr(doc, selector, attr, index) {
	if (index > 0) {
		var elem = doc.querySelectorAll(selector).item(index);
		return elem ? elem.getAttribute(attr) : null;
	}
	var elem = doc.querySelector(selector);
	return elem ? elem.getAttribute(attr) : null;
}

function text(doc, selector, index) {
	if (index > 0) {
		var elem = doc.querySelectorAll(selector).item(index);
		return elem ? elem.textContent : null;
	}
	var elem = doc.querySelector(selector);
	return elem ? elem.textContent : null;
}
```

```
// attr()/text()
function attr(doc,selector,attr,index){if(index>0){var elem=doc.querySelectorAll(selector).item(index);return elem?elem.getAttribute(attr):null}var elem=doc.querySelector(selector);return elem?elem.getAttribute(attr):null}function text(doc,selector,index){if(index>0){var elem=doc.querySelectorAll(selector).item(index);return elem?elem.textContent:null}var elem=doc.querySelector(selector);return elem?elem.textContent:null}
```