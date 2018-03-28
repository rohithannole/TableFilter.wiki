<p>To perform advanced searches from text-box filters, you can use the following advanced operators: </p>

<table>
    <tr>
        <th>Operator</th>
        <th>Description</th>
        <th>Type</th>
        <th>Example</th>
    </tr>
    <tr>
        <td><code>&lt;</code></td>
        <td>Match values lower than search term</td>
        <td>number</td>
        <td>&lt;1412</td>
    </tr>
    <tr>
        <td><code>&lt;=</code></td>
        <td>Match values lower than or equal to search term</td>
        <td>number</td>
        <td>&lt;=1412</td>
    </tr>
    <tr>
        <td><code>&gt;</code></td>
        <td>Match values greater than search term</td>
        <td>number</td>
        <td>&gt;1412</td>
    </tr>
    <tr>
        <td><code>&gt;=</code></td>
        <td>Match values greater than or equal to search term</td>
        <td>number</td>
        <td>&gt;=1412</td>
    </tr>
    <tr>
        <td><code>=</code></td>
        <td>Exact match: match only the whole search term(s)</td>
        <td>string / number</td>
        <td>=Sydney</td>
    </tr>
    <tr>
        <td><code>*</code></td>
        <td>Partial match of search term(s) (default operator)</td>
        <td>string / number</td>
        <td>*Syd</td>
    </tr>
    <tr>
        <td><code>!</code></td>
        <td>Match data different from search term(s)</td>
        <td>string / number</td>
        <td>!Sydney</td>
    </tr>
    <tr>
        <td><code>{</code></td>
        <td>Match data starting with search term</td>
        <td>string / number</td>
        <td>{S</td>
    </tr>
    <tr>
        <td><code>}</code></td>
        <td>Match data ending with search term</td>
        <td>string / number</td>
        <td>}y</td>
    </tr>
    <tr>
        <td><code>||</code></td>
        <td>Match data containing at least one of the search term(s)</td>
        <td>string / number</td>
        <td>Sydney || Adelaide</td>
    </tr>
    <tr>
        <td><code>&amp;&amp;</code></td>
        <td>Match data containing all search terms</td>
        <td>string / number</td>
        <td>&gt;4.3 &amp;&amp; &lt;25.3</td>
    </tr>
    <tr>
        <td><code>[empty]</code></td>
        <td>Match empty data</td>
        <td></td>
        <td>[empty]</td>
    </tr>
    <tr>
        <td><code>[nonempty]</code></td>
        <td>Match data which is not empty</td>
        <td></td>
        <td>[nonempty]</td>
    </tr>
    <tr>
        <td><code>rgx:</code></td>
        <td>Use a regular expression to match data</td>
        <td></td>
        <td>rgx:de$</td>
    </tr>
</table>

Be wary of whitespace in expressions: >= 10/11/2012 is incorrect, >=10/11/2012 is correct. 