# Kilian Valkhof

Kilian Valkhof is a web developer who is part of Elektron and is also the founder of Polypane, a web browser for developers to build and improve their websites. He has already built more than 20 websites and counting.

## Stop using Javascript!

Out of all the 3 languages, JS is the most breakable, then CSS and HTML. This makes a lot of sense if you work a lot with progressive enhancement. If you're developing, it's very easy to use too much data with Javascript. But, browser makers are listening and are implementing the stuff we built by hand. There's a saying for this: Once you learn something, you don't learn it again. That means that everything we build in a browsers, just keeps working. The functionality keeps working, but that doesn't mean there are better ways to achieve it. S

So if something is built, you can try to find better ways to apply that in the coming years of your career. Here are a few ways or methods you can apply instead of Javascript:

### Custom toggles
On the web, you have checkboxes that you can use so users can select something with their mouse. and on touchscreens, you have switches and toggles. But, you're much better off using checkboxes and preferring to style that as a toggle with CSS. This helps with browser functionality and accessibility while still being usable on your phone. It's much better than looking for an easy fix on the internet that uses unnecessary JS, for example.

These checkboxes are also known as "replaced content", and this refers to elements such as images or input fields, where the browser renders them with their own space allocation rather than being styled directly through CSS. This means that while the browser knows where to place them, it doesn't allow as much styling flexibility compared to other elements. The CSS ```appearance:none``` ensures that these elements function properly and maintain their intended appearance across different browsers and devices, and you can ass the pseudoelements ::before and ::after to make your own custom appearances for your toggle button.


In the past, when developers needed to toggle a button on non-mouse devices, they often used outline:none to remove the focus outline. However, for better accessibility, it's now recommended to use focus-visible instead. This ensures that users navigating with keyboards or other non-mouse input methods can still easily identify which element has focus, improving the overall usability and inclusivity of the interface.

### Datalists
Datalists, built into HTML, offer suggestions in web browser input fields. When users type, they receive automatic suggestions and can continue typing or select from options in a dropdown menu. This simplifies data input, making it more efficient and convenient.

```
<datalist id="browsers">
  <option value="Edge">
  <option value="Firefox">
  <option value="Chrome">
  <option value="Opera">
  <option value="Safari">
</datalist>
```
### Color picker
The ```input type=color``` feature in HTML triggers a color picker when clicked, providing users with a palette of color options. However, the browser controls the entire screen for selecting colors, and JavaScript is restricted from interacting with this process due to security concerns.

```  
<label for="favorite-color">Select a color:</label>
<input type="color" id="favorite-color" name="favorite-color" value="#ff0000"> 
```

### Color schemes

There are light, dark and custom schemes you can implement on your website or app. For example, by using ```color-scheme: dark``` in CSS, you're telling the browser to switch to a dark mode theme, matching your operating system's choice. This keeps input elements in line with the overall look of your system, making everything more consistent and easy on the eyes.

``` 
input { 
    color-scheme: dark; 
}
```


### Smooth in page transitions
When you click on a link to navigate to another page on a website, it happens instantly, which can be annoying. In the past, developers used jQuery to create smooth transitions for this, but it required hundreds of lines of JavaScript code. Now, you can achieve the same effect with just one line of CSS: ```scroll-behavior: smooth```. This adds a smooth transition. For people sensitive to motion, such as those with motion sickness or balance issues, you can use a media query, like ```prefers-reduced-motion: no-preference```, to maintain smooth navigation.

### Navigation and header layouts
If you have a header that stays put as you scroll, the ```scroll-margin``` only affects scrolling actions. You can't style fixed elements based on what part of the page is targeted, and it changes depending on the screen size. So instead, you can use ```position: sticky``` to keep elements in view while scrolling.

### Carousels en sliders
Scroll-snap api’s in CSS
Hiermee kan je sliders maken die snappen aan de rand van het omliggende element.
Scroll snap type op de parent
Scroll snap align op child

Oh snap video van Adam argyle

### Accordions and modals
Accordions are a helpful way to organize your webpage. You can use ```details``` and ```summary``` elements for this. They let you split up content and make it easier to understand. If you want some content to be visible right away, you can set it to open with the details tag. The open feature automatically updates to show what's open. You can also personalize the little triangle indicator using the ```::marker``` pseudo-element. Plus, you can use ```[open]``` to apply styles specifically when something is open. For a hover effect and to show it's interactive, you can use ```summary:hover```.

### <dialog>
(Heeft wel een beetje JS nodig om te te tonen)
Is nieuw element in html wat je kan gebruiken om je gebruiker keuzes te maken in de vorm van een modal
<dialog>
<form method=“dialog”>
<h1>A pretty good dialog</h1>
<button type=“submit”>Close</button>
</form>
</dialog>

<button onclick=“$$(‘dialog’).showModal()”>Show the dialog</button>

Dialog backdrop
Kijk in whatsapp groep

### Container queries
Werkt beetje als media queries maar ipv dat je kijkt naar hoe breed is mn browser is het hoe breed is mijn omliggende element
Container-type
Flex (gebruik unit cqw - container query unit)
En
@container (min-width: px) 
Afhankelijk van de container kan je het ook stylen

### Parent selector :has()
Zoek meer op online
Kan vergelijken met if else javascript

polypane.app/where-is-has/
New css selectors

Stop using JS in the future
Field-sizing
Polypane.app/field-sizing
Input en text area meeschalen 
Zet fixed width om ervoor te zorgen dat het niet zooooooo breed wordt als je bijv typt

### Masonry layout
Grid-template-rows: masonry;

<selectlist>
<option>
Zoek online op
Werkt momenteel in chrome and polypane

Scroll driven animations - Chrome
