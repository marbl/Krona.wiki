**Example:**<br/>
<br/>
[xml file](http://krona.sourceforge.net/examples/xml.txt)<br/>[Krona chart](http://krona.sourceforge.net/examples/xml.krona.html)

**Tag hierarchy:**

    <krona ...>
        <attributes magnitude="sample_attr_1">
            <attribute ...>sample_attr_1</attribute>
            <attribute ...>sample_attr_2</attribute>
            <list>sample_list_1</list>
        </attributes>
        <color ...></color>
        <datasets>
            <dataset>set1</dataset>
            <dataset>set2</dataset>
        </datasets>
        <node name="root">
            <sample_attr_1>
                <val>7</val>
                <val>5</val>
            </sample_attr_1>
            <sample_attr_2>...</sample_attr_2>
            <sample_list_1>
                <vals>
                    <val>12</val>
                    <val>15</val>
                </vals>
                <vals>...</vals>
            </sample_list_1>
            <node name="child">...</node>
        </node>
    </krona>

<br/>
**Definitions:**

* **<code>&lt;krona ...&gt;...&lt;/krona&gt;</code>**
    * The chart specification must be within a single one of these tags.
    * **Attribtues**
        * **<code>collapse</code>** (optional) - If "true" (the default), the chart will start out collapsed.
        * **<code>key</code>** (optional) - If "true" (the default), the key will start out visible.
    * **Contains**
        * **<code>&lt;attributes&gt;</code>** - Defines attributes that nodes can have.
        * **<code>&lt;datasets&gt;</code>** (optional) - Defines names of datasets, if the chart has more than one dataset.
        * **<code>&lt;node&gt;</code>** - A node that represents the root of the chart and contains other nodes.
* **<code>&lt;attributes magnitude="..."&gt;...&lt;/attributes&gt;</code>**
    * A list of attributes that nodes can have.
    * **Attributes**
        * **<code>magnitude</code>** - Specifies the name of the node attribute to be used for the magnitude of the node.
    * **Contains**
        * **<code>&lt;attribute&gt;</code>** (multiple)
        * **<code>&lt;list&gt;</code>** (optional, multiple)
* **<code>&lt;attribute ...&gt;...&lt;attribute&gt;</code>**
    * Specifies a node attribute
    * **Attributes**
        * **<code>display</code>** (optional) - Specifies how the node attribute should be labeled when node information is displayed. If omitted, the node attribute will not be displayed.
        * **<code>mono</code>** (optional) - If "true", instances of this attribute with a single value will use that value for all datasets, rather than using it only for the first (and assuming missing values for the rest).
        * **<code>listNode</code>** (optional) - The name of a <code>&lt;list&gt;</code> attribute to be displayed when this attribute is clicked. List values will only be shown for the node.
        * **<code>listAll</code>** (optional) - The name of a <code>&lt;list&gt;</code> attribute to be displayed when this attribute is clicked. The values shown will be a combined list for the node and all of its descendants.
        * **<code>hrefBase</code>** (optional) - A base url to use as a prefix when attributes of this type specify a value for <code>href</code>.
        * **<code>target</code>** (optional) - A target window name to use if attributes of this type specify a value for <code>href</code>.
    * **Contains**
        * The name of the attribute, as it will appear in tag names within <code>&lt;node&gt;</code> tags.
* **<code>&lt;list&gt;...&lt;/list&gt;</code>**
    * Specifies a node attribute that is a list of values. The values can be displayed by setting <code>listNode</code> or <code>listAll</code> attribute of an <code>&lt;attribute&gt;</code> tag to the name of the <code>&lt;list&gt;</code> tag (see <code>&lt;attribute&gt;</code> above).
    * **Contains**
        * The name of the list attribute
* **<code>&lt;color attribute="..." valueStart="..." valueEnd="..." hueStart="..." hueEnd="..." ...&gt;&lt;/color></code>**
    * Specifies a color gradient that the chart can be colored by.
    * **Attributes**
        * **<code>attribute</code>** - The name of the node attribute that color will be based on.
        * **<code>valueStart</code>** - The value of the node attribute that will correspond with the beginning of the hue range.
        * **<code>valueEnd</code>** - The value of the node attribute that will correspond with the end of the hue range.
        * **<code>hueStart</code>** - The beginning of the hue gradient.
        * **<code>hueEnd</code>** - The end of the hue gradient.
        * **<code>default</code>** (optional) - If "true", the color gradient will be enabled when the chart is loaded.
* **<code>&lt;datasets&gt;...&lt;/datasets&gt;</code>**
    * A list of dataset names. Required if there is more than one dataset.
    * **Contains**
        * **<code>&lt;dataset&gt;</code>**
* **<code>&lt;dataset&gt;...&lt;/dataset&gt;</code>**
    * Specifies how each dataset should be labelled in the list of datasets.
    * **Contains**
        * The name of the dataset
* **<code>&lt;node&gt;...&lt;/node&gt;</code>**
    * Specifies a node of the chart hierarchy.
    * **Attributes**
        * **<code>name</code>** - The name to be displayed for the node
        * **<code>href</code>** (optional) - A link for the node name to have when it is displayed in the node information
    * **Contains**
        * **<code>&lt;\[node attribute]&gt;</code>** (multiple) - Tags whose names correspond to node attributes defined in the <code>&lt;attributes&gt;</code> tag.
* **<code>&lt;&#91;node attribute]&gt;</code>**
    * Tag whose name corresponds to a node attribute defined in the <code>&lt;attributes&gt;</code> tag.
    * **Contains**
        * **<code>&lt;val&gt;</code>** (normal attributes, multiple) - A value of the node attribute for one dataset. Value tags should be in the order of the datasets they belong to. The tags can be empty, and there can be fewer value tags than datasets. Values for datasets beyond the number of value tags listed will not be displayed, unless <code>mono</code> is "true" for the <code>attribute</code> (see above).
        * **<code>&lt;vals&gt;</code>** (list attributes, single) - A list of values of the node attribute for one dataset. The tags should be in the order of the datasets they belong to. They can be empty, and there can be fewer tags than datasets. Lists of values for datasets beyond the number of tags listed will be considered empty.
* **<code>&lt;val&gt;</code>**
    * A value of a node attribute for one dataset.
    * **Attributes**
        * **<code>href</code>** (optional) - A url to link the value to when it is displayed. If <code>hrefBase</code> is set for the <code>attribute</code>, the url will be prefixed by the value of <code>hrefBase</code>.
    * **Contains**
        * A value
* **<code>&lt;vals&gt;</code>**
    * A list of values of the node attribute for one dataset. 
    * **Contains**
        * **<code>&lt;val&gt;</code>** (multiple) - Values in the list.
