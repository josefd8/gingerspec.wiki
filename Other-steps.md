***

check these examples:
* [Example 1](https://github.com/PrivaliaTech/gingerspec/blob/master/src/test/resources/features/titlesReplacements.feature)
* [Example 2](https://github.com/PrivaliaTech/gingerspec/blob/master/src/test/resources/features/replacementScenarioOutline.feature)
* [Example 3](https://github.com/PrivaliaTech/gingerspec/blob/master/src/test/resources/features/readFileToVariable.feature)
* [Example 4](https://github.com/PrivaliaTech/gingerspec/blob/master/src/test/resources/features/outlineReplacements.feature)
* [Example 5](https://github.com/PrivaliaTech/gingerspec/blob/master/src/test/resources/features/createJSONFile.feature)

For a complete list of steps definitions related to other useful functionality, please check the corresponding class in the javadoc [here](https://javadoc.io/doc/com.github.privaliatech/gingerspec/latest/com/privalia/qa/specs/UtilsGSpec.html)

***


### @Given("^I save \'(.+?)\' in variable \'(.+?)\'$")

Saves value for future use.

    Given I save '12345678' in variable 'password"'


### @When("^I wait '(\\d+?)' seconds?$")

Static wait used to halt the execution of the feature for a given amount of seconds. After the time completes, the remaining steps in the feature are executed

Example

    When I wait '10' seconds

This step is commonly used to wait for a background operation to complete, so next steps wont return false negatives.

Bad, checking immediately if the page contains an element

    Given I securely browse to 'mypage.com:80'
    And I browse to '/login'
    Then '1' elements exists with 'xpath://*[@id="menus"]/div/div/ul/li[5]'

Good, providing a time to wait for all elements in the page to load

    Given I securely browse to 'mypage.com:80'
    And I browse to '/login'
    Then I wait '3' seconds
    Then '1' elements exists with 'xpath://*[@id="menus"]/div/div/ul/li[5]'

This gives the system enough time to load all elements in the DOM, making less likely to return an error when looking for a specific element.

This step completely halts the operation of the feature for the given time and could reduce performance (increase the feature execution time) if used too frequently or if the time used is unnecessarily large. Try to use a reasonable time in your tests, or in the case of cucumber related scenarios, there is a much better alternative to the static wait: The waiting with pooling step


### @Then("^an exception '(.+?)' thrown( with class '(.+?)'( and message like '(.+?)')?)?")

Checks if an exception is/is not thrown during the execution of the previos step. It can also check the exception class and the message of the exception

Checking if any exception is thrown

    When I execute a jdbc select 'SELECT count(*) FROM crossdataTables''
    Then an exception 'IS NOT' thrown

Checking if not exception is thrown

    Given I execute 'CREATE TABLE newCatalog.newTable'
    Then an exception 'IS' thrown

Checking if a particular exception is thrown

    When I delete the stream 'testStreamACK0'
    Then an exception 'IS' thrown with class 'PrivaliaEngineConnectionException' and message like 'Acknowledge timeout expired'


### @When("^I create file '(.+?)' based on '(.+?)' as '(.+?)' with:$")

Creates a JSON file in the /target/test-classes directory of the project with the specified name. This file can later be referenced using $(pwd)/target/test-classes/fileName. This steps receives a datatable with a list of all modifications to be performed in the seed file (ADD, REPLACE, APPEND, ADDTO, etc)


You can specify a seed file that uses the contents of another file to create a single merged file with ADDTO. For example

    Given I create file 'testCreateFilePlain.json' based on 'schemas/testCreateFile.json' as 'json' with:
      | $.key2 | ADDTO | ${file:UTF-8:src/test/resources/schemas/testCreateFileReplacePlainText.json} | string |

Will create a file with name testCreateFilePlain under /target/test-classes, using'schemas/testCreateFile.json' as template, changing the value $.key2 with the contents of schemas/testCreateFileReplacePlainText.json as string

<table  class="confluenceTable">

<tbody>

<tr>

<td  colspan="1"  class="confluenceTd">

<pre>schemas/testCreateFile.json</pre>

</td>

<td  colspan="1"  class="confluenceTd">

<pre>schemas/testCreateFileReplacePlainText.json</pre>

</td>

<td  colspan="1"  class="confluenceTd">resulting file (testCreateFilePlain.json)</td>

</tr>

<tr>

<th  class="confluenceTh">

<p>

<br>

</p>

<div  class="code panel pdl conf-macro output-block"  style="border-width: 1px;"  data-hasbody="true"  data-macro-name="code">

<div  class="codeContent panelContent pdl">

<div>

<div  id="highlighter_49247"  class="syntaxhighlighter sh-confluence nogutter js">

<div  class="toolbar">

<span>

<a  href="#"  class="toolbar_item command_help help">?</a>

</span>

</div>

<table  border="0"  cellpadding="0"  cellspacing="0">

<tbody>

<tr>

<td  class="code">

<div  class="container"  title="Hint: double-click to select code">

<div  class="line number1 index0 alt2">

<code  class="js plain">{</code>

</div>

<div  class="line number2 index1 alt1">

<code  class="js spaces">&nbsp;&nbsp;</code>

<code  class="js string">"key1"</code>

<code  class="js plain">: </code>

<code  class="js string">"value1"</code>

<code  class="js plain">,</code>

</div>

<div  class="line number3 index2 alt2">

<code  class="js spaces">&nbsp;&nbsp;</code>

<code  class="js string">"key2"</code>

<code  class="js plain">: [],</code>

</div>

<div  class="line number4 index3 alt1">

<code  class="js spaces">&nbsp;&nbsp;</code>

<code  class="js string">"key3"</code>

<code  class="js plain">: {</code>

</div>

<div  class="line number5 index4 alt2">

<code  class="js spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code>

<code  class="js string">"key3_1"</code>

<code  class="js plain">: </code>

<code  class="js string">"value3_1"</code>

<code  class="js plain">,</code>

</div>

<div  class="line number6 index5 alt1">

<code  class="js spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code>

<code  class="js string">"key3_2"</code>

<code  class="js plain">: </code>

<code  class="js string">"value3_2"</code>

</div>

<div  class="line number7 index6 alt2">

<code  class="js spaces">&nbsp;&nbsp;</code>

<code  class="js plain">}</code>

</div>

<div  class="line number8 index7 alt1">

<code  class="js plain">}</code>

</div>

</div>

</td>

</tr>

</tbody>

</table>

</div>

</div>

</div>

</div>

</th>

<th  class="confluenceTh">

<pre>new_string_value</pre>

</th>

<th  class="confluenceTh">

<p>

<br>

</p>

<div  class="code panel pdl conf-macro output-block"  style="border-width: 1px;"  data-hasbody="true"  data-macro-name="code">

<div  class="codeContent panelContent pdl">

<div>

<div  id="highlighter_521156"  class="syntaxhighlighter sh-confluence nogutter js">

<div  class="toolbar">

<span>

<a  href="#"  class="toolbar_item command_help help">?</a>

</span>

</div>

<table  border="0"  cellpadding="0"  cellspacing="0">

<tbody>

<tr>

<td  class="code">

<div  class="container"  title="Hint: double-click to select code">

<div  class="line number1 index0 alt2">

<code  class="js plain">{</code>

</div>

<div  class="line number2 index1 alt1">

<code  class="js spaces">&nbsp;&nbsp;</code>

<code  class="js string">"key1"</code>

<code  class="js plain">: </code>

<code  class="js string">"value1"</code>

<code  class="js plain">,</code>

</div>

<div  class="line number3 index2 alt2">

<code  class="js spaces">&nbsp;&nbsp;</code>

<code  class="js string">"key2"</code>

<code  class="js plain">: [</code>

</div>

<div  class="line number4 index3 alt1">

<code  class="js spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code>

<code  class="js string">"new_string_value"</code>

</div>

<div  class="line number5 index4 alt2">

<code  class="js spaces">&nbsp;&nbsp;</code>

<code  class="js plain">],</code>

</div>

<div  class="line number6 index5 alt1">

<code  class="js spaces">&nbsp;&nbsp;</code>

<code  class="js string">"key3"</code>

<code  class="js plain">: {</code>

</div>

<div  class="line number7 index6 alt2">

<code  class="js spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code>

<code  class="js string">"key3_2"</code>

<code  class="js plain">: </code>

<code  class="js string">"value3_2"</code>

<code  class="js plain">,</code>

</div>

<div  class="line number8 index7 alt1">

<code  class="js spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code>

<code  class="js string">"key3_1"</code>

<code  class="js plain">: </code>

<code  class="js string">"value3_1"</code>

</div>

<div  class="line number9 index8 alt2">

<code  class="js spaces">&nbsp;&nbsp;</code>

<code  class="js plain">}</code>

</div>

<div  class="line number10 index9 alt1">

<code  class="js plain">}</code>

</div>

</div>

</td>

</tr>

</tbody>

</table>

</div>

</div>

</div>

</div>

</th>

</tr>

</tbody>

</table>

The library will try to cast the contents of the schemas/testCreateFileReplacePlainText.json to the specified type:

 1. string: like in the abode example 
 2. boolean: true|false 
 3. object: A JSON object 
 4. number: numeric type value 
 5. array: a representation of an array ( ["new_value_1", "new_value_2"])

You can also use ADDTO to reference other created files, for example

    Given I create file 'testCreatePrevious.json' based on 'schemas/testCreatePreviousFile.json' as 'json' with:
      | $.key_previous_1 | UPDATE | value_previous_2 | string |
    Then I create file 'testCreatePreviousFinal.json' based on 'schemas/testCreateFile.json' as 'json' with:
      | $.key2 | ADDTO | ${file:UTF-8:target/test-classes/testCreatePrevious.json} | object |


First step will create a file testCreatePrevious.json under /target/test-classes, using 'schemas/testCreatePreviousFile.json' as template, changing the value $.key_previous_1 with 'value_previous_2' as string

<table class="confluenceTable tablesorter tablesorter-default" role="grid"><thead><tr role="row" class="tablesorter-headerRow"><th class="confluenceTh tablesorter-header sortableHeader tablesorter-headerUnSorted" data-column="0" tabindex="0" scope="col" role="columnheader" aria-disabled="false" unselectable="on" aria-sort="none" aria-label="schemas/testCreatePreviousFile.json: No sort applied, activate to apply an ascending sort" style="user-select: none;"><div class="tablesorter-header-inner"><span>schemas/testCreatePreviousFile.json</span></div></th><th class="confluenceTh tablesorter-header sortableHeader tablesorter-headerUnSorted" data-column="1" tabindex="0" scope="col" role="columnheader" aria-disabled="false" unselectable="on" aria-sort="none" aria-label="UPDATE: No sort applied, activate to apply an ascending sort" style="user-select: none;"><div class="tablesorter-header-inner"><pre>UPDATE</pre></div></th><th class="confluenceTh tablesorter-header sortableHeader tablesorter-headerUnSorted" data-column="2" tabindex="0" scope="col" role="columnheader" aria-disabled="false" unselectable="on" aria-sort="none" aria-label="Final result (testCreatePrevious.json): No sort applied, activate to apply an ascending sort" style="user-select: none;"><div class="tablesorter-header-inner">Final result (<span>testCreatePrevious.json)</span></div></th></tr></thead><tbody aria-live="polite" aria-relevant="all"><tr role="row"><td class="confluenceTd"><div class="code panel pdl conf-macro output-block" style="border-width: 1px;" data-hasbody="true" data-macro-name="code"><div class="codeContent panelContent pdl">
<div><div id="highlighter_50280" class="syntaxhighlighter sh-confluence nogutter  js"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="code"><div class="container" title="Hint: double-click to select code"><div class="line number1 index0 alt2"><code class="js plain">{</code></div><div class="line number2 index1 alt1"><code class="js spaces">&nbsp;&nbsp;</code><code class="js string">"key_previous_1"</code><code class="js plain">: </code><code class="js string">"value_previous_1"</code></div><div class="line number3 index2 alt2"><code class="js plain">}</code></div></div></td></tr></tbody></table></div></div>
</div></div></td><td class="confluenceTd"><pre>$.key_previous_1 -&gt; value_previous_2</pre></td><td class="confluenceTd"><div class="code panel pdl conf-macro output-block" style="border-width: 1px;" data-hasbody="true" data-macro-name="code"><div class="codeContent panelContent pdl">
<div><div id="highlighter_550135" class="syntaxhighlighter sh-confluence nogutter  js"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="code"><div class="container" title="Hint: double-click to select code"><div class="line number1 index0 alt2"><code class="js plain">{</code></div><div class="line number2 index1 alt1"><code class="js spaces">&nbsp;&nbsp;</code><code class="js string">"key_previous_1"</code><code class="js plain">: </code><code class="js string">"value_previous_2"</code></div><div class="line number3 index2 alt2"><code class="js plain">}</code></div></div></td></tr></tbody></table></div></div>
</div></div></td></tr></tbody></table>


The second step will use the contents of the previously created testCreatePrevious.json (under /target/test-classes), and will insert it into $.key2 of 'schemas/testCreateFile.json' 

<table class="confluenceTable tablesorter tablesorter-default" role="grid"><thead><tr role="row" class="tablesorter-headerRow"><th class="confluenceTh tablesorter-header sortableHeader tablesorter-headerUnSorted" data-column="0" tabindex="0" scope="col" role="columnheader" aria-disabled="false" unselectable="on" aria-sort="none" aria-label="schemas/testCreateFile.json: No sort applied, activate to apply an ascending sort" style="user-select: none;"><div class="tablesorter-header-inner"><pre style="white-space: pre-wrap;color: rgb(51,51,51);font-weight: 400;">schemas/testCreateFile.json</pre></div></th><th class="confluenceTh tablesorter-header sortableHeader tablesorter-headerUnSorted" data-column="1" tabindex="0" scope="col" role="columnheader" aria-disabled="false" unselectable="on" aria-sort="none" aria-label="/target/test-classes/testCreatePrevious.json: No sort applied, activate to apply an ascending sort" style="user-select: none;"><div class="tablesorter-header-inner">/target/test-classes/testCreatePrevious.json</div></th><th class="confluenceTh tablesorter-header sortableHeader tablesorter-headerUnSorted" data-column="2" tabindex="0" scope="col" role="columnheader" aria-disabled="false" unselectable="on" aria-sort="none" aria-label="/target/test-classes/testCreatePreviousFinal.json: No sort applied, activate to apply an ascending sort" style="user-select: none;"><div class="tablesorter-header-inner">/target/test-classes/testCreatePreviousFinal.json</div></th></tr></thead><tbody aria-live="polite" aria-relevant="all"><tr role="row"><td class="confluenceTd"><div class="code panel pdl conf-macro output-block" style="border-width: 1px;" data-hasbody="true" data-macro-name="code"><div class="codeContent panelContent pdl">
<div><div id="highlighter_188406" class="syntaxhighlighter sh-confluence nogutter  js"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="code"><div class="container" title="Hint: double-click to select code"><div class="line number1 index0 alt2"><code class="js plain">{</code></div><div class="line number2 index1 alt1"><code class="js spaces">&nbsp;&nbsp;</code><code class="js string">"key1"</code><code class="js plain">: </code><code class="js string">"value1"</code><code class="js plain">,</code></div><div class="line number3 index2 alt2"><code class="js spaces">&nbsp;&nbsp;</code><code class="js string">"key2"</code><code class="js plain">: [],</code></div><div class="line number4 index3 alt1"><code class="js spaces">&nbsp;&nbsp;</code><code class="js string">"key3"</code><code class="js plain">: {</code></div><div class="line number5 index4 alt2"><code class="js spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="js string">"key3_1"</code><code class="js plain">: </code><code class="js string">"value3_1"</code><code class="js plain">,</code></div><div class="line number6 index5 alt1"><code class="js spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="js string">"key3_2"</code><code class="js plain">: </code><code class="js string">"value3_2"</code></div><div class="line number7 index6 alt2"><code class="js spaces">&nbsp;&nbsp;</code><code class="js plain">}</code></div><div class="line number8 index7 alt1"><code class="js plain">}</code></div></div></td></tr></tbody></table></div></div>
</div></div></td><td class="confluenceTd"><div class="code panel pdl conf-macro output-block" style="border-width: 1px;" data-hasbody="true" data-macro-name="code"><div class="codeContent panelContent pdl">
<div><div id="highlighter_864119" class="syntaxhighlighter sh-confluence nogutter  js"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="code"><div class="container" title="Hint: double-click to select code"><div class="line number1 index0 alt2"><code class="js plain">{</code></div><div class="line number2 index1 alt1"><code class="js spaces">&nbsp;&nbsp;</code><code class="js string">"key_previous_1"</code><code class="js plain">:&nbsp;&nbsp; </code><code class="js string">"value_previous_2"</code></div><div class="line number3 index2 alt2"><code class="js plain">}</code></div></div></td></tr></tbody></table></div></div>
</div></div></td><td class="confluenceTd"><div class="code panel pdl conf-macro output-block" style="border-width: 1px;" data-hasbody="true" data-macro-name="code"><div class="codeContent panelContent pdl">
<div><div id="highlighter_953858" class="syntaxhighlighter sh-confluence nogutter  js"><div class="toolbar"><span><a href="#" class="toolbar_item command_help help">?</a></span></div><table border="0" cellpadding="0" cellspacing="0"><tbody><tr><td class="code"><div class="container" title="Hint: double-click to select code"><div class="line number1 index0 alt2"><code class="js plain">{</code></div><div class="line number2 index1 alt1"><code class="js spaces">&nbsp;&nbsp;</code><code class="js string">"key1"</code><code class="js plain">: </code><code class="js string">"value1"</code><code class="js plain">,</code></div><div class="line number3 index2 alt2"><code class="js spaces">&nbsp;&nbsp;</code><code class="js string">"key2"</code><code class="js plain">: [</code></div><div class="line number4 index3 alt1"><code class="js spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="js plain">{</code></div><div class="line number5 index4 alt2"><code class="js spaces">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="js string">"key_previous_1"</code><code class="js plain">: </code><code class="js string">"value_previous_2"</code></div><div class="line number6 index5 alt1"><code class="js spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="js plain">}</code></div><div class="line number7 index6 alt2"><code class="js spaces">&nbsp;&nbsp;</code><code class="js plain">],</code></div><div class="line number8 index7 alt1"><code class="js spaces">&nbsp;&nbsp;</code><code class="js string">"key3"</code><code class="js plain">: {</code></div><div class="line number9 index8 alt2"><code class="js spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="js string">"key3_2"</code><code class="js plain">: </code><code class="js string">"value3_2"</code><code class="js plain">,</code></div><div class="line number10 index9 alt1"><code class="js spaces">&nbsp;&nbsp;&nbsp;&nbsp;</code><code class="js string">"key3_1"</code><code class="js plain">: </code><code class="js string">"value3_1"</code></div><div class="line number11 index10 alt2"><code class="js spaces">&nbsp;&nbsp;</code><code class="js plain">}</code></div><div class="line number12 index11 alt1"><code class="js plain">}</code></div></div></td></tr></tbody></table></div></div>
</div></div></td></tr></tbody></table>



### @When("^I read file '(.+?)' as '(.+?)' and save it in environment variable '(.+?)' with:$")

Read the file passed as parameter, perform the modifications specified and save the result in the environment variable passed as parameter

Using a json file and updating its contents

    Given I read file 'schemas/testCreateFile.json' as 'json' and save it in environment variable 'myjson' with:
     | $.key1 | UPDATE | new_value     | n/a   |
     | $.key2 | ADDTO  | ["new_value"] | array |


Reading a plain text file and editin its contents

     Given I read file 'schemas/krb5.conf' as 'string' and save it in environment variable 'mystring' with:
     | foo | REPLACE | bar | n/a |


### @When("^I read file '(.+?)' as '(.+?)' and save it in environment variable '(.+?)'$")

Read the file passed as parameter and save the result in the environment variable passed as parameter. Unlike the previos example, if no modifications are necessary in the file, there is no need to specify a datatable with modifications

Example

    Given I read file 'schemas/testCreateFile.json' as 'json' and save it in environment variable 'myjson'
