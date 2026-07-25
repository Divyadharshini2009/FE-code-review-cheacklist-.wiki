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

</body></html><!--EndFragment-->
</body>
</html>