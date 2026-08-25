<html><body>
<!--StartFragment--><html><head></head><body><h1>Frontend Code Review Checklist</h1>
<h2>What is a code review?</h2>
<p>It ensures changes are functional, secure, and maintainable. Key areas to evaluate include Functionality (does it meet requirements?), Readability (is it easy to understand?), Security (are inputs sanitized?), Error Handling, and Test Coverage.</p>
<p><em>See the table below.</em></p>
<img width="772" height="363" alt="image" src="https://github.com/user-attachments/assets/7fc6c285-d751-42da-8d18-17cae95bceb7" />

<h2>Explanation with a Real-Time Scenario</h2>
<h1>Consider we are reviewing an E-Commerce Product Page</h1>
<h2>Scenario</h2>
<p>A frontend developer has built the <strong>Product Details Page</strong> for an online shopping website.</p>
<p>The page contains:</p>
<ul>
<li>Product Image</li>
<li>Product Information</li>
<li>Size &amp; Color Selector</li>
<li>Quantity Selector</li>
<li>Add to Cart Button</li>
<li>Customer Reviews</li>
<li>Related Products</li>
</ul>
<p>Initially, everything works, but during the frontend code review, several issues are discovered.</p>
<h2>1. Component Design</h2>
<p>Imagine you're tasked with building an e-commerce product page — the one where a customer sees a pair of sneakers, some photos, a price, an "Add to Cart" button, reviews, and maybe some recommended products below.</p>
<h3>Single Responsibility</h3>
<p>While developing an e-commerce product page, a frontend developer initially creates a single component called <code>ProductPage</code> that displays product images, product details, customer reviews, related products, manages the quantity selector, handles the "Add to Cart" action, and even fetches product data from the API.</p>
<p>At first, this approach seems simple because all the code is in one place. However, as new requirements arrive — such as adding a wishlist, product ratings, or discount banners — the component becomes increasingly large and difficult to manage.</p>
<p>So it can be sorted out by assigning a component to perform one specific responsibility instead of handling multiple unrelated tasks.</p>
<p><strong>Eg:</strong></p>
<ul>
<li><code>ProductInfo</code> — Shows product name, price, and description.</li>
<li><code>QuantitySelector</code> — Handles quantity changes.</li>
<li><code>AddToCartButton</code> — Adds the selected product to the cart.</li>
<li><code>ProductGallery</code> — Displays product images.</li>
</ul>
<h3>Reusability and Avoiding Duplicate Code</h3>
<p>While developing the e-commerce website, the frontend developer creates separate buttons for <strong>"Add to Cart," "Buy Now,"</strong> and <strong>"Wishlist."</strong> Although these buttons look almost identical, each one has its own HTML, CSS, and JavaScript code. Later, when the design team changes the button style, the developer has to update every button individually. This increases development time and creates a risk of inconsistent designs if one button is missed.</p>
<p>So this can be sorted out by creating a single reusable <code>Button</code> component that can be customized using properties (props) such as text, color, icon, or variant — instead of writing the same code multiple times.</p>
<h2>2. State Management</h2>
<p><strong>Definition:</strong> Store shared data in one place, avoid duplicating state across components, and ensure all parts of the application use the same, up-to-date information.</p>
<h3>a. State is used only when necessary</h3>
<p>On the e-commerce product page, the selected <strong>size</strong>, <strong>color</strong>, and <strong>quantity</strong> change based on user interaction, so they should be stored as state. However, fixed information like the company logo or static product description does not need state. Using state only for changing data reduces unnecessary re-renders and keeps the application efficient.</p>
<h3>b. State is updated correctly without direct mutation</h3>
<p>Direct mutation means changing the original state object or array directly instead of creating a new one.</p>
<p><strong>Scenario:</strong> A customer visits an e-commerce website and adds a <strong>T-shirt</strong> to the cart. Initially, the cart contains the item shown below. The customer clicks the <strong>"+"</strong> button to increase the quantity.</p>

<p align="center">
  <img width="170" height="98" alt="image" src="https://github.com/user-attachments/assets/d178b641-55d3-4061-a375-683d73df652b" />
</p>

<p><strong>Direct Mutation (Wrong):</strong></p>

<p align="center">
  <img width="169" height="57" alt="image" src="https://github.com/user-attachments/assets/4329d502-5b84-47af-a21f-93b5f7812122" />
</p>
<p>What happened?</p>
<ul>
<li>The developer changed the <strong>same cart object</strong> from quantity 1 to 2.</li>
<li>React compares the old state and the new state.</li>
<li>Since both point to the <strong>same object in memory</strong>, React may think <strong>nothing changed</strong>.</li>
<li>As a result, the cart on the screen might still display <strong>1</strong>, even though the data was changed internally.</li>
</ul>
<h3>c. Local or global state is chosen appropriately</h3>
<p>This concept is about <strong>where you should store the state</strong>.</p>
<p><strong>Local State</strong></p>
<p>Imagine a customer is viewing a <strong>T-shirt</strong> on the product page. They increase the quantity from <strong>1</strong> to <strong>2</strong> before clicking <strong>"Add to Cart."</strong> This quantity is only needed <strong>within the Product Page component</strong> — no other page (like the Home page or Checkout page) needs to know about it yet. Therefore, it is best to store it as <strong>local state</strong>.</p>
<p><strong>Example:</strong></p>
<ul>
<li>Selected quantity</li>
<li>Selected size</li>
<li>Selected color</li>
</ul>
<p>These values are only relevant while the user is on the product page.</p>
<p><strong>Global State</strong></p>
<p>Now the customer clicks <strong>"Add to Cart."</strong> The shopping cart must now be available on:</p>
<ul>
<li>The <strong>Product Page</strong> (to show "Added to Cart")</li>
<li>The <strong>Cart Page</strong> (to display all selected products)</li>
<li>The <strong>Checkout Page</strong> (to calculate the total amount)</li>
<li>The <strong>Navigation Bar</strong> (to show the cart item count)</li>
</ul>
<p>If each page kept its own separate cart, they would quickly become inconsistent. For example, the cart page might show <strong>3 items</strong>, while the navigation bar still shows <strong>2 items</strong>.</p>
<p>To avoid this, the cart data is stored in <strong>global state</strong>, so every page reads and updates the <strong>same shared data</strong>.</p>
<h2>3. Reusability</h2>
<h3>a. Common UI is extracted into reusable components</h3>
<p>An e-commerce website uses the same <strong>Button</strong>, <strong>Product Card</strong>, and <strong>Rating</strong> components on the Home, Product, Wishlist, and Cart pages. Instead of creating these UI elements repeatedly, the developer creates them once as reusable components and uses them wherever needed. This ensures a consistent design and makes future updates easier.</p>
<h3>b. Duplicate logic is avoided by reusing functions or hooks</h3>
<p>Both the <strong>Product Page</strong> and <strong>Wishlist Page</strong> need to calculate the discounted price of a product. Instead of writing the same calculation in multiple components, the developer creates a reusable function or custom hook that both pages can use. If the discount formula changes, it only needs to be updated in one place. <em>See Image 4 .</em>
<img width="733" height="169" alt="image" src="https://github.com/user-attachments/assets/5abb4220-c5c2-4c79-8cca-7055f21c5416" />
</p>
<p><strong>With a Custom Hook</strong></p>

<p>The developer creates one reusable hook.</p>

<p align="center">
  <img width="159" height="41" alt="image" src="https://github.com/user-attachments/assets/8193f9aa-0918-49f0-a8bd-c70cb5e8eb4a" />
</p>

<p>Now both pages simply use it.</p>

<p align="center">
  <img width="160" height="164" alt="image" src="https://github.com/user-attachments/assets/df41ce9c-1c79-4fb0-92c6-b1de48743393" />
</p>
<p>If the discount rule changes, only the hook changes. Every page automatically gets the update.</p>
<hr>
<h2>4. Performance</h2>

<p>Performance is about making sure that the application loads quickly, responds smoothly to user actions, and does not use unnecessary resources.</p>

<p>During a frontend code review, we check whether the application contains unnecessary re-renders, large or unoptimized images, unnecessary API calls, or other code that can make the website slow.</p>

<h3>a. Unnecessary Re-renders are Avoided</h3>

<p>A re-render happens when React updates a component because its state or props have changed. Re-renders are normal, but unnecessary re-renders can affect the performance of the application.</p>

<p><strong>Scenario:</strong> Imagine we are reviewing the same e-commerce product page. The page contains:</p>

<ul>
<li>Product Image</li>
<li>Product Information</li>
<li>Quantity Selector</li>
<li>Add to Cart Button</li>
<li>Customer Reviews</li>
<li>Related Products</li>
</ul>

<p>The customer clicks the <strong>"+"</strong> button to increase the product quantity from <strong>1</strong> to <strong>2</strong>.</p>

<p>Only the quantity-related part of the page needs to update. However, if the entire Product Page unnecessarily re-renders every time the quantity changes, it may cause extra processing.</p>

<p><strong>Problem:</strong></p>

<ul>
<li>The quantity changes from 1 to 2.</li>
<li>The entire Product Page is rendered again.</li>
<li>Product reviews, related products, and other components may also be processed even though their data has not changed.</li>
<li>As the application becomes larger, these unnecessary operations can affect performance.</li>
</ul>

<p><strong>How to improve it:</strong></p>

<ul>
<li>Keep state only in the component that needs it.</li>
<li>Avoid unnecessary state updates.</li>
<li>Break large components into smaller components.</li>
<li>Pass only the required props to child components.</li>
<li>Use React optimization techniques when they are actually needed.</li>
</ul>

<p><strong>Example:</strong></p>

<p>Instead of keeping the quantity state for the entire Product Page, it can be handled inside the <code>QuantitySelector</code> component when the value is only required there.</p>

<p>This reduces unnecessary updates and makes the application easier to maintain.</p>

<h3>b. Images and Assets are Optimized</h3>

<p>Images are an important part of an e-commerce website. Product pages may contain multiple product images, banners, icons, and other assets.</p>

<p><strong>Scenario:</strong> Suppose a product page displays five high-resolution product images. Each image is several megabytes in size.</p>

<p>When a customer opens the page, the browser has to download these large files. This can make the page load slowly, especially for users with a slow internet connection or a low-performance device.</p>

<p><strong>Problem:</strong></p>

<ul>
<li>Large images increase page loading time.</li>
<li>More network data is used.</li>
<li>The user may have to wait before seeing the product.</li>
<li>Mobile users may experience slower loading.</li>
</ul>

<p><strong>How to improve it:</strong></p>

<ul>
<li>Compress large images before using them.</li>
<li>Use suitable image formats such as WebP when appropriate.</li>
<li>Use images with suitable dimensions instead of unnecessarily large images.</li>
<li>Remove unused assets.</li>
<li>Load images only when they are needed, especially for content below the visible area.</li>
</ul>

<p><strong>Example:</strong></p>

<p>Instead of using a 5000 × 5000 pixel image for a product thumbnail, the developer can provide an appropriately sized image that matches the actual display area.</p>

<p>This reduces the amount of data downloaded and improves the loading speed of the product page.</p>

<p><strong>Expected Result:</strong> The application should load quickly, respond smoothly to user actions, and avoid unnecessary use of CPU, memory, and network resources.</p>

<hr>

<h2>5. Accessibility</h2>

<p>Accessibility means designing the application so that it can be used by people with different abilities. A frontend application should not depend only on visual information or mouse interaction.</p>

<p>During a code review, we check whether images have meaningful alternative text, forms can be used with a keyboard, semantic HTML is used correctly, and text has sufficient color contrast.</p>

<h3>a. Images Have Meaningful <code>alt</code> Text</h3>

<p>The <code>alt</code> attribute provides a text alternative for an image. It is useful for users who use screen readers and also helps when an image cannot be displayed.</p>

<p><strong>Scenario:</strong> The e-commerce product page contains an image of a black running shoe.</p>

<p>A developer may write:</p>

<pre><code>&lt;img src="shoe.jpg" alt="image"&gt;</code></pre>

<p>This does not provide useful information to a user who cannot see the image.</p>

<p>A better description would be:</p>

<pre><code>&lt;img src="shoe.jpg" alt="Black running shoe"&gt;</code></pre>

<p>The alternative text should describe the important information provided by the image.</p>

<p><strong>Good practices:</strong></p>

<ul>
<li>Use meaningful <code>alt</code> text for informative images.</li>
<li>Do not use meaningless text such as <code>"image1"</code> or <code>"photo"</code>.</li>
<li>Decorative images can use an empty <code>alt=""</code> when appropriate.</li>
<li>Do not add unnecessary descriptions when the surrounding text already provides the same information.</li>
</ul>

<p><strong>Expected Result:</strong> Users who cannot see the image should still be able to understand its important purpose or information.</p>

<h3>b. Forms Have Proper Labels and Keyboard Support</h3>

<p>Forms should be easy to understand and operate. Every input field should have a clear label, and important controls should be accessible using the keyboard.</p>

<p><strong>Scenario:</strong> Suppose the e-commerce website contains a checkout form with fields for:</p>

<ul>
<li>Name</li>
<li>Email</li>
<li>Phone Number</li>
<li>Address</li>
</ul>

<p>A poorly designed form may display only placeholder text without providing a proper label.</p>

<p>A better implementation uses a proper <code>&lt;label&gt;</code> element.</p>

<pre><code>&lt;label for="email"&gt;Email Address&lt;/label&gt;
&lt;input type="email" id="email"&gt;</code></pre>

<p>This clearly connects the label with the input field.</p>

<p><strong>Keyboard Support:</strong></p>

<p>A user should be able to navigate through the form using the <strong>Tab</strong> key and interact with buttons using the keyboard.</p>

<p><strong>Good practices:</strong></p>

<ul>
<li>Use proper labels for form fields.</li>
<li>Make buttons and links keyboard accessible.</li>
<li>Maintain a logical keyboard navigation order.</li>
<li>Do not make important actions available only through mouse interaction.</li>
<li>Display clear error messages when the user enters invalid information.</li>
</ul>

<p><strong>Example:</strong> A customer should be able to select a size, change the quantity, and activate the <strong>"Add to Cart"</strong> button without using a mouse.</p>

<h3>c. Semantic HTML and Sufficient Color Contrast are Used</h3>

<p>Semantic HTML means using HTML elements according to their purpose. This makes the structure of the page easier for browsers, search engines, and assistive technologies to understand.</p>

<p><strong>Example:</strong></p>

<pre><code>&lt;header&gt;
    &lt;nav&gt;...&lt;/nav&gt;
&lt;/header&gt;

&lt;main&gt;
    &lt;section&gt;
        &lt;h1&gt;Product Name&lt;/h1&gt;
        ...
    &lt;/section&gt;
&lt;/main&gt;

&lt;footer&gt;...&lt;/footer&gt;</code></pre>

<p>Instead of using <code>&lt;div&gt;</code> elements for everything, meaningful HTML elements should be used wherever appropriate.</p>

<p><strong>Color Contrast:</strong></p>

<p>Text should have enough contrast with its background so that users can read it easily.</p>

<p><strong>Scenario:</strong> Suppose the product price is displayed using very light gray text on a white background. Although the text is technically visible, it may be difficult for some users to read.</p>

<p>The developer should choose a text and background combination that provides sufficient contrast.</p>

<p><strong>Good practices:</strong></p>

<ul>
<li>Use semantic HTML elements.</li>
<li>Use proper heading levels.</li>
<li>Do not use color as the only way to communicate important information.</li>
<li>Maintain sufficient contrast between text and background.</li>
<li>Make interactive elements clearly identifiable.</li>
</ul>

<p><strong>Expected Result:</strong> The website should be understandable and usable by users with different abilities, including users who rely on keyboards or assistive technologies.</p>

<hr>

<h2>6. Responsiveness</h2>

<p>Responsiveness means ensuring that the application works correctly on different screen sizes and devices such as mobile phones, tablets, laptops, and desktop computers.</p>

<p>A responsive design should automatically adjust the layout according to the available screen size.</p>

<h3>a. UI Works Correctly on Mobile, Tablet, and Desktop</h3>

<p><strong>Scenario:</strong> Consider our e-commerce product page.</p>

<p>On a desktop screen, the page may display the product image on the left and product information on the right.</p>

<p>For example:</p>

<ul>
<li>Product Image → Left side</li>
<li>Product Information → Right side</li>
<li>Customer Reviews → Below the product section</li>
</ul>

<p>However, when the same page is opened on a mobile phone, there may not be enough horizontal space to maintain the same layout.</p>

<p>The product image and product information should therefore be arranged vertically.</p>

<p><strong>Desktop:</strong></p>

<pre><code>Product Image     Product Information
                  Price
                  Size
                  Quantity
                  Add to Cart</code></pre>

<p><strong>Mobile:</strong></p>

<pre><code>Product Image

Product Information
Price
Size
Quantity
Add to Cart</code></pre>

<p><strong>Things to check during code review:</strong></p>

<ul>
<li>Content should not overlap.</li>
<li>Text should remain readable.</li>
<li>Images should fit within the screen.</li>
<li>Buttons should be easy to click or tap.</li>
<li>Navigation should remain usable.</li>
<li>Horizontal scrolling should be avoided unless it is intentionally required.</li>
<li>Important content should not disappear on smaller screens.</li>
</ul>

<h3>b. Layout Uses Responsive Design Techniques</h3>

<p>Responsive design can be achieved using CSS techniques such as <strong>Flexbox, CSS Grid, media queries, and relative units</strong>.</p>

<p><strong>Scenario:</strong> Suppose the Product Page contains two sections: <code>ProductImage</code> and <code>ProductInformation</code>.</p>

<p>On a large screen, they can be displayed side-by-side using Flexbox.</p>

<pre><code>.product-container {
    display: flex;
    gap: 20px;
}</code></pre>

<p>For smaller screens, a media query can change the layout to a vertical arrangement.</p>

<pre><code>@media (max-width: 768px) {
    .product-container {
        flex-direction: column;
    }
}</code></pre>

<p>This allows the same page to adapt to different screen sizes.</p>

<p><strong>Common responsive techniques:</strong></p>

<ul>
<li><strong>Flexbox</strong> – Used to create flexible rows and columns.</li>
<li><strong>CSS Grid</strong> – Used to create responsive page layouts.</li>
<li><strong>Media Queries</strong> – Used to apply different styles at different screen sizes.</li>
<li><strong>Relative Units</strong> – Units such as %, rem, and vw can help elements adjust to available space.</li>
<li><strong>Flexible Images</strong> – Images should resize within their containers instead of overflowing the screen.</li>
</ul>

<h3>c. Testing Responsiveness</h3>

<p>During a frontend code review, the application should be tested at different screen sizes.</p>

<p><strong>Example testing:</strong></p>

<ul>
<li>Desktop screen – Check the complete product layout.</li>
<li>Tablet screen – Check whether sections fit correctly.</li>
<li>Mobile screen – Check buttons, text, images, and navigation.</li>
</ul>

<p>Browser developer tools can also be used to simulate different device sizes.</p>

<p><strong>Expected Result:</strong> The application should provide a consistent and usable experience across mobile, tablet, and desktop devices without layout breaking or important content becoming inaccessible.</p>

<hr>

</body></html><!--EndFragment-->
</body>
</html>
