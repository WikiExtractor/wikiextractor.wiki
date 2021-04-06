Document files contains a series of Wikipedia articles, represented each by an XML &lt;tt&gt;doc&lt;/tt&gt; element:
 <doc>...</doc>
 <doc>...</doc>
 ...
 <doc>...</doc>

The element &lt;tt&gt;doc&lt;/tt&gt; has the following attributes:
* &lt;tt&gt;id&lt;/tt&gt;, which identifies the document by means of a unique serial number
* &lt;tt&gt;url&lt;/tt&gt;, which provides the URL of the original Wikipedia page.

The content of a &lt;tt&gt;doc&lt;/tt&gt; element consists of pure text, one sentence per line.

Here is an example of a &lt;tt&gt;doc&lt;/tt&gt; element:

 <doc id="2" url="http://it.wikipedia.org/wiki/Harmonium">
 Harmonium.
 L'harmonium è uno strumento musicale azionato con una tastiera, detta manuale.
 Sono stati costruiti anche alcuni harmonium con due manuali.
 ...
 </doc>

Notice that because of Wikipedia conventions, the first sentence is the title of the article.

Such documents are produced by [Wikipedia Extractor](https://github.com/attardi/wikiextractor) .
