# CSS Selector Answers

1. **Element selector:** Selects every HTML element with a given tag name. Example: 'p' selects all paragraph elements.
2. **Class selector:** Selects elements with a particular class. Example: '.product' selects all elements with the class 'product'.
3. **ID selector:** Selects the element with a particular ID. Example: '#featured-product' selects the featured product.
4. **Descendant selector:** Selects matching elements anywhere inside another element. Example: '.product p' selects paragraphs inside a product.
5. **Child selector:** Selects matching elements that are direct children. Example: '.product > h3' selects an 'h3' directly inside a product.
6. **Pseudo-class selector:** Selects an element in a particular state or position. Example: button:hover' selects a button while the pointer is over it.

## Selectors demonstrated

- All products: '.product'
- Product titles: '.product h3'
- Product prices: '.price'
- Featured product: '.product.featured' or '#featured-product'
- Featured product button: '.featured button'
- Disabled button: 'button:disabled'
- First product: '.product-list > .product:first-child'
- Last product: '.product-list > .product:last-child'
- Hovered buttons: 'button:hover'
- First letters of product titles: '.product-title::first-letter'

## What I understand

A selector tells CSS which HTML elements should receive a style. Element selectors use tag names, class selectors can be reused, and IDs identify a particular element. Descendant and child selectors describe relationships between elements. Pseudo-classes such as ':hover', ':disabled', ':first-child' and ':last-child' select elements based on state or position. '::first-letter' is a pseudo-element because it targets part of an element.