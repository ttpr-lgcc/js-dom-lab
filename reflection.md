1. Array.isArray(divList) returns false even though divList looks like an array. Why is that, and which workaround did you use in TODO 2 (and why)?

divList is an "HTMLCollection" or "NodeList", which are array-like objects but not actual JavaScript Arrays. I used the spread operator ("...") inside square brackets to create a real array. The real array is neccessary so I could use standard array methods like ".forEach()" to iterate over the elements.

2. What does event.preventDefault() do in TODO 5, and what happens if you forget it? (Try removing it and see.)

It prevent the website from reloading when submitted the form. When I removed it by the time I submited, it reloads immediately and the changes were not seen as the change was only made to the frontend of the website. 

3. In TODO 4a you used btn.dataset.member instead of writing four separate event listeners. Why is the data-* approach better as the app grows?

The "data-*" approach allows me to write a single, event listener instead of hardcoding one for every button. When I add many new crew members to the HTML, and the JavaScript won't need to change at all to support them. It keeps the code scalable without repeating the same code. 

4. .innerText vs .innerHTML — when would you reach for each one? Bonus: what's a security risk with putting user-typed text into .innerHTML?

I would normally use ".innerText" when I want to update or read plain text, as it safely ignores HTML tags. I would use ".innerHTML" only when I explicitly need the browser to render HTML markup (like "<strong>" or "<li>").

The security risk is Cross-Site Scripting (XSS). If you put raw user input into `.innerHTML`, a malicious user can inject `<script>` tags or event handlers that run harmful JavaScript code in other users' browsers.