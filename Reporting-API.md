This is a proposal for a new reporting API. The current API has hardcoded logic to build a report for files that are copied and command output that is gathered, but the rest is left to a plugin-formatted string of HTML. The goal of this reporting API would be to easily allow plugins to structure additional reporting information through a small and simple interface.

The following is what creating a report might look like from the plugin author's point of view. Each plugin would be allowed a single section to work with. Inside this section they can add blocks of text, lists of information, or blocks of per-formatted text.

```python
from sos.reporting import Section, Block, List, Pre

def setup(self):
    my_section = Section(name="Example Plugin Custom Reporting Section")
    my_block = Block("This is most likely some non-formatted textual information.")
    my_list = List()
    my_list.add("an item")
    my_list.add("another item")
    my_pre = Pre("This is pre-formatted text, most likely command output.")
    my_section.add(my_block)
    my_section.add(my_list)
    my_section.add(my_pre)

    self.set_report_section(my_section)
```
Items should appear in the order that they are added to their containers and should accept text input almost exclusively.

While designing the final format of the report is outside the scope of this document, a possible rendering from the above API could be like the following XML snippet:

```xml
<section name="Example Plugin Custom Reporting Section">
  <block>This is most likely some non-formatted textual information.</block>
  <list>
    <item>an item</item>
    <item>another item</item>
  </list>
  <pre>This is pre-formatted text, most likely command output.</pre>
</section>
```

Making writing a plugin easy is one of the primary goals of SoSReport. So in addition to the most basic usage of the reporting objects, convenient usage should be supplied. For example, build a list should be as easy as:

```python
from sos.reporting import List

my_list = List(['an item', 'another item'])
```

Also, building a section should be similarly easy:

```python
from sos.reporting import Block, Section

block_one = Block("some text")
block_two = Block("more text")

my_section = Section(name="My Section", content=[block_one, block_two])
```

Currently reports are HTML only and it is useful to provide links from items at the top of the report to the relevant sections below. To accomplish this each reporting object should provide a name and href attribute to house the necessary bits of information to provide links in final formats that support linking.

```python
from sos.reporting import List

my_list = List(name="Largest files")
my_list.add("some file", href="../some_file.txt")
```

The above might render into something that looks like the following:

```html
<h3>Largest files</h3>
<ul>
  <li>
    <a href="../some_file.txt">some file</a>
  </li>
</ul>
```