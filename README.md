Using the span Tag for Parts of Text in HTML
Description

The <span> tag is used to apply styles to small parts of text.

The <span> element itself has no visual effect.

Styles (like color, font-size, etc.) are applied via CSS.

This allows you to style specific words or phrases inside a paragraph.

Example:
<p>
    This is a paragraph with <span class="red">text</span>.
</p>

.red {
    color: red;
}

Task

Given the following code:

<p>
    Lorem ipsum <span class="xxx">dolor sit</span> amet.
</p>
<p>
    <span class="xxx">Lorem ipsum</span> dolor sit amet.
</p>


Set the font size of all elements with the class xxx to 30px.
