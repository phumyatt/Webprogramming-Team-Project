# Webprogramming
Online ordering website

#Group name:Team Two

Member: 
       1.민 엉엉 소이(23101034)
       
       2.아리운바타르 아리운볼
       
       3.표먓되(23101222)
        
       4.까웅수산(25101154)

#member1(민 엉엉 소이)
# 1. Homepage Development (Member 1)

## 1.1 Project Overview and Planning

My main responsibility in this group project was developing the homepage for our online Thai food ordering website, Team Two. The main purpose of the homepage is to introduce the website to visitors, present its services, and provide easy navigation to other sections of the website.

I wanted the homepage to be simple, attractive, and easy to understand. Since this is a food ordering website, I decided to use a large food image, clear headings, and noticeable buttons to encourage visitors to explore the menu and place orders.

The homepage was designed mainly for customers who want to browse Thai food and order online without going through complicated steps.

## 1.2 HTML Structure and Content Design

I used semantic HTML elements to organize the homepage and make its structure easier to understand and maintain.

The main HTML elements I used include:

- `<header>` – Contains the website logo and main navigation menu.
- `<nav>` – Provides navigation links to Home, Menu, Cart, Order, My Account, and Contact, as well as the Notifications icon.
- `<main>` – Contains the main content of the website.
- `<section>` – Organizes the homepage into the hero section and feature section.
- `<article>` – Separates the three main service features.
- `<footer>` – Displays the website copyright information and current date and time.

The homepage itself consists of two main parts. The first is the hero section, which introduces the online food ordering service with the heading "Order Your Favorite Thai Food Online", a short description, and a single Order Now button that directs users to the Menu section. The Menu link in the navigation bar provides direct access from other pages, so a separate View Menu button is no longer needed.

The second part is the feature section, which highlights three main advantages of the service: Fast Delivery, Fresh Ingredients, and Authentic Recipes.

I also included alternative text for the main food image to improve accessibility for users who rely on screen readers.

## 1.3 CSS Design and User Interface

For the visual design, I chose a dark background with orange highlights to create a modern appearance while keeping the food image as the main visual focus.

The main CSS techniques I used include:

- CSS Grid: Used to arrange the hero section into two columns, with the text on the left and the food image on the right.
- Flexbox: Used to align the navigation menu, homepage action button, and feature items.
- Responsive Typography: Used the `clamp()` function to adjust heading and paragraph sizes depending on the screen width.
- Background Images: Added a background image to create visual depth.
- Hover Effects: Added transitions to buttons to make interactions feel more responsive.
- Media Queries: Adjusted the layout for tablet and mobile screen sizes.

For smaller screens, the two-column hero layout changes into a single-column layout. The feature section also changes into a vertical arrangement on mobile devices.

I also used consistent spacing, rounded corners, and contrasting colors to make the interface easier to navigate.

## 1.4 JavaScript Functionality

Besides the HTML and CSS, I also worked on JavaScript functionality related to the website's navigation and footer.

One important feature is the navigation system. I used JavaScript to control which website section is displayed when users click the navigation links.

The `showPage()` function checks the URL hash and displays the corresponding section while hiding the other sections. It also updates the active navigation link so users can identify which page they are currently viewing.

I used the `hashchange` event listener to detect changes in the URL and automatically update the displayed section.

Another feature I implemented was the dynamic date and time in the footer. The `updateDateTime()` function uses JavaScript's `Date()` object to retrieve the current date and time. The `setInterval()` function updates this information every second.

I also added a notification message for the Notifications navigation link. Since the notification feature is not fully developed, clicking it currently displays a message saying that the feature is coming soon.

## 1.5 Testing and Evaluation

During development, I focused on checking the homepage layout, navigation, and responsiveness.

The main areas that should be checked include:

1. Navigation: Clicking Home, Menu, Cart, Order, My Account, and Contact should display the correct section.
2. Homepage Buttons: The Order Now button should direct users to the menu section. The homepage should display only this primary button, and the Menu navigation link should provide direct access to the menu from other sections.
3. Responsive Layout: The homepage should adjust its layout when viewed on desktop, tablet, and mobile screens.
4. Visual Elements: The background image, food image, icons, and buttons should display correctly.
5. Dynamic Footer: The date and time should update automatically every second.
6. Notifications: Clicking the notification icon should display the appropriate temporary message.

Overall, the homepage provides a clear introduction to the website and connects the different sections through a simple navigation system.

One limitation is that the notification feature is currently a placeholder rather than a fully functional notification system. In the future, it could be improved by connecting it to actual order updates.


#member2(아리운바타르 아리운볼)- menu developer 
1. Website Planning and Requirements Analysis
2. The menu section lets visitors quickly see what food and drinks are available, read about each item, and start an order. It is inspired by Coupang Eats. The target users are university students and busy workers who often browse on a phone and want clear prices and descriptions.

Functional requirements from the assignment:

At least 5 items, each with name, price, description, image and link.
Show/hide description on click.
Hover effects on buttons and links.
Responsive, mobile-friendly layout.
Anchor link from the navigation to #menu.
One additional feature: [add to cart / search and filter].

2. HTML STRUCTURE AND CONTENT DESIGN

The menu uses semanticHTML5: a <section id="menu"> with an <h2> heading, and one <article> for each item, because each card is self-contained content. Each card contains an <img> with descriptive alt text, an <h3> item name, the price, a <button> to show details, a hidden description, and an order link. The navigation <nav> links to the section with href="#menu". Using the same structure for every item keeps the code consistent and easy to style and script. For accessibility, I used real buttons (keyboard friendly), meaningful alt text, a logical heading order and readable colour contrast.

3. CSS DESIGN AND USER INTERFACE DEVELOPMENT

The cards use CSS Grid: grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)), so the columns adjust automatically from desktop to mobile. A media query makes the layout one column on small screens, and images use max-width: 100% and object-fit: cover. For typography I used [font], with bold item names and the price in the accent colour [colour]. Padding, gaps, rounded corners and a soft shadow separate the cards. Buttons and links change colour on hover, and cards [lift slightly] with a smooth transition, which shows users what is clickable.

4. JAVASCRIPT FUNCTIONALITY AND INTERACTIVITY

Each card's button has a click event listener that toggles the description and changes the button text between "Show details" and "Hide details". This updates the DOM without reloading the page.

js
document.querySelectorAll('.toggle-desc').forEach(btn => {
  btn.addEventListener('click', () => {
    const desc = btn.nextElementSibling;
    desc.hidden = !desc.hidden;
    btn.textContent = desc.hidden ? 'Show details' : 'Hide details';
  });
});

For the additional feature, [describe in 2 to 3 sentences: for add to cart, clicking Order adds the item to a cart array and updates the count and total in the DOM; for search, an input event hides cards that do not match the typed text]. I used plain JavaScript, as the assignment requires, and kept all code in script.js.

5. Testing, Evaluation and Reflection
5.1 Testing
Test	Expected result	Result
Click "Menu" in navigation	Scrolls to menu section	[Pass]
Count items	At least 5, with all details	[Pass]
Click Show details twice	Description shows, then hides	[Pass]
Hover buttons and links	Visual change	[Pass]
[Add to cart / search]	[Expected behaviour]	[Pass]
Mobile width	Cards in one column	[Pass]

Insert screenshots: desktop, mobile, description open, hover, extra feature.

5.2 Evaluation and limitations

The menu is easy to scan and the interactions are simple. Its limits are that the menu data is written directly in the HTML and that there is no backend, so orders are only simulated.

5.3 Future improvements

Store menu items in a JavaScript array or JSON file, add category tabs, and keep the cart saved with localStorage.

5.4 Personal reflection

Working on the menu section helped me understand how HTML, CSS and JavaScript fit together. I used CSS Grid for a layout that adapts to any screen, and I learned how to use event listeners to show and hide descriptions without reloading the page. The hardest part was keeping all cards the same size on small screens, which I fixed with minmax() and object-fit: cover. I also learned to test after every change, because small mistakes such as a wrong class name or file path can break a feature.

#member3(표먓되)

# Member 3 – Shopping Cart and Order System

## 1. Website Planning and Requirements Analysis

### 1.1 Project Overview

As Member 3 of Team Two, I was responsible for designing and developing the Shopping Cart and Order System for our online Thai food ordering website.

The main purpose of this section is to allow customers to manage selected food items, review prices, enter delivery information, confirm orders, and access their previous order history.

The system was developed using HTML, CSS, and Vanilla JavaScript without requiring a backend server.

### 1.2 Objectives

- Provide a simple and convenient online ordering experience.
- Allow customers to manage selected food items efficiently.
- Automatically calculate order prices and delivery fees.
- Reduce errors through delivery form validation.
- Integrate the ordering system with the Menu and Account sections.
- Provide order history and reorder functionality.
- Support different screen sizes through responsive design.

### 1.3 Target Users

- Customers who want to order Thai food online.
- Customers who want to review their selected food items before ordering.
- Registered users who want to reuse their saved delivery information.
- Returning customers who want to reorder previously purchased meals.
- Guest users who want to place orders without creating an account.

### 1.4 User Flow and Sitemap

The ordering process follows the structure below:

    Menu
      |
      Add to Cart
      |
      Shopping Cart
      |
      Review Items and Total Price
      |
      Proceed to Checkout
      |
      Delivery Information
      |-- My Account
      |-- Other
      |
      Confirm Demo Order
      |
      Order Confirmation
      |
      Previous Orders
      |
      Order Again

The Cart and Order pages are connected to the Menu and Account sections to provide a complete ordering workflow.

### 1.5 Functional Requirements

| Feature | Description |
|---|---|
| Add to Cart | Add selected food items to the shopping cart |
| Quantity Management | Increase or decrease item quantities |
| Remove Item | Remove unwanted food items |
| Cart Counter | Display the total quantity of selected items |
| Price Calculation | Automatically calculate subtotal and total |
| Delivery Fee | Apply a standard delivery fee |
| Free Delivery | Provide free delivery for orders of ₩30,000 or more |
| Delivery Progress | Display progress toward free delivery |
| Checkout | Collect customer delivery information |
| Account Integration | Retrieve saved account information |
| Form Validation | Prevent incomplete or invalid orders |
| Order Confirmation | Display successful order confirmation |
| Previous Orders | Display completed demo orders |
| Reorder | Add previous order items back to the cart |
| Local Storage | Maintain cart and order history data |
| Responsive Design | Support desktop, tablet, and mobile layouts |

---

## 2. HTML Structure and Content Design

### 2.1 Shopping Cart Structure

The Shopping Cart section was implemented in `index.html` using semantic HTML elements.

The section contains:

- Continue Shopping navigation link.
- Shopping cart heading.
- Dynamically generated food items.
- Food images and names.
- Individual item prices.
- Quantity adjustment buttons.
- Remove item buttons.
- Order summary.
- Delivery information banner.
- Free delivery progress bar.
- Subtotal, delivery fee, and total price.
- Proceed to Checkout button.

The cart item container uses the ID `cart-items`, allowing JavaScript to dynamically display and update selected food items.

The order summary is separated from the cart items using an `<aside>` element.

### 2.2 Order and Checkout Structure

The Order section contains a delivery information form and an order summary sidebar.

The delivery form includes:

- Delivery Information Source.
- My Account or Other selection.
- Full Name.
- Phone Number.
- Email Address.
- Delivery Address.
- Special Instructions.
- Payment Method.
- Confirm Demo Order button.

The payment method is Cash on Delivery for demonstration purposes.

The checkout sidebar contains two main sections:

1. Previous Orders.
2. Current Order Summary.

Previous Orders is positioned above the current order summary so that returning customers can easily access their order history.

### 2.3 Order Confirmation

After a valid demo order is submitted, the website displays an order confirmation section containing:

- Order confirmation icon.
- Success message.
- Back to Home button.
- View Previous Orders button.

This provides clear visual feedback to customers after completing the ordering process.

### 2.4 Semantic HTML and Accessibility

The following semantic elements and accessibility attributes were used:

| Element or Attribute | Purpose |
|---|---|
| `<section>` | Organizes Cart and Order pages |
| `<article>` | Represents individual cart items and order history cards |
| `<aside>` | Separates order summaries from main content |
| `<form>` | Collects delivery information |
| `<label>` | Identifies form input fields |
| `<input>` | Collects customer information |
| `<textarea>` | Collects delivery addresses and special instructions |
| `<select>` | Provides delivery source and payment options |
| `<button>` | Supports interactive actions |
| `required` | Prevents submission of incomplete required fields |
| `aria-label` | Provides accessible descriptions for cart controls |
| `aria-expanded` | Indicates the visibility of order history |
| `aria-controls` | Connects the history toggle to its content |
| `role="status"` | Provides status feedback |
| `alt` | Provides alternative descriptions for food images |

The form also uses autocomplete attributes to improve the convenience of entering names, phone numbers, email addresses, and delivery addresses.

These features improve content organization, accessibility, and usability.

---

## 3. CSS Design and User Interface Development

### 3.1 Visual Design

The Cart and Order pages follow the consistent black and orange theme of the Team Two website.

The interface was designed to be modern, visually organized, and easy to navigate.

### 3.2 Color Scheme

| Design Element | Color Code |
|---|---|
| Main Background | #0b0b0b |
| Card Background | #171717 |
| Primary Orange | #ff7800 |
| Secondary Orange | #ff9638 |
| Main Text | #ffffff |
| Secondary Text | #b7b7b7 |
| Border | #303030 |
| Success and Free Delivery | #70d99a |

Orange is used for important buttons, prices, icons, and interactive elements.

Green is used to indicate free delivery and confirmed order status.

Red is used for remove item controls to distinguish destructive actions from normal actions.

### 3.3 Typography

Arial, Helvetica, and sans-serif fonts are used to maintain a clean and readable interface.

Different font sizes and weights are applied to create a clear visual hierarchy between:

- Page headings.
- Food names.
- Form labels.
- Product prices.
- Order totals.
- Secondary descriptions.

### 3.4 CSS Grid Layout

CSS Grid is used to organize the Cart and Checkout pages into two columns.

The main layout uses:

    grid-template-columns:
      minmax(0, 1.8fr) minmax(0, 1fr);

The left column displays cart items or the delivery form.

The right column displays the order summary and previous orders.

This layout allows customers to review their order information while managing their cart or completing the checkout form.

### 3.5 CSS Flexbox

Flexbox is used to organize individual interface components, including:

- Cart item images and information.
- Quantity adjustment buttons.
- Order summary rows.
- Delivery information banners.
- Previous order cards.
- Checkout sidebar.
- Price and total alignment.

Flexbox improves element alignment and spacing while supporting flexible layouts.

### 3.6 Responsive Design

CSS media queries are used to adapt the interface to different screen sizes.

| Screen Width | Layout Behavior |
|---|---|
| Desktop | Two-column Cart and Checkout layouts |
| 1100px and below | Cart item content can wrap |
| 900px and below | Cart and Checkout layouts change to a single column |
| Smaller mobile screens | Responsive spacing and component arrangement |

The responsive design allows users to access the ordering system on computers, tablets, and mobile devices.

### 3.7 User Experience Design

The following interface features were implemented to improve the user experience:

- Clearly visible action buttons.
- Hover effects and smooth transitions.
- Rounded cards and consistent spacing.
- Highlighted prices and order totals.
- Animated free delivery progress bar.
- Empty cart messages.
- Disabled checkout button when the cart is empty.
- Toast notifications.
- Order confirmation feedback.
- Scrollable previous order history.
- Show and Hide controls for order history.
- Visible keyboard focus indicators.

These design decisions help customers understand the ordering process and interact with the website efficiently.

---

## 4. JavaScript Functionality and Interactivity

### 4.1 Shopping Cart Management

JavaScript is used to manage the shopping cart dynamically.

Food information is retrieved from the Menu section through HTML data attributes:

- data-id
- data-name
- data-price
- data-image

Each cart item is represented as a JavaScript object containing:

    {
      id: "1",
      name: "Pad Thai",
      price: 12000,
      image: "images/pad-thai.jpg",
      quantity: 1
    }

When a customer clicks Add to Cart, the system checks whether the selected food already exists in the cart.

If the item already exists, its quantity increases.

Otherwise, a new item is added to the cart array.

This prevents duplicate cart entries and makes quantity management more efficient.

### 4.2 Quantity Management

Customers can increase or decrease food quantities using the plus and minus buttons.

The `changeQuantity()` function updates the quantity of the selected item.

The `removeItem()` function removes an unwanted item from the cart.

Whenever the cart changes, the system updates:

- Item quantities.
- Cart counter.
- Individual item totals.
- Subtotal.
- Delivery fee.
- Final order total.
- Free delivery progress.

The updated cart information is also saved to browser Local Storage.

### 4.3 Automatic Price Calculation

The system automatically calculates order prices using JavaScript.

The subtotal is calculated using the following formula:

    Subtotal = Sum of (Item Price × Quantity)

The standard delivery fee is ₩3,000.

The delivery fee depends on the subtotal:

| Order Subtotal | Delivery Fee |
|---|---:|
| Empty cart | ₩0 |
| Below ₩30,000 | ₩3,000 |
| ₩30,000 or more | ₩0 |

The final total is calculated as:

    Total = Subtotal + Delivery Fee

Example 1:

    Pad Thai × 1 = ₩12,000
    Green Curry × 1 = ₩13,000

    Subtotal = ₩25,000
    Delivery Fee = ₩3,000
    Total = ₩28,000

Example 2:

    Pad Thai × 1 = ₩12,000
    Thai Fried Rice × 1 = ₩11,000
    Mango Sticky Rice × 1 = ₩7,000

    Subtotal = ₩30,000
    Delivery Fee = ₩0
    Total = ₩30,000

The `formatPrice()` function formats prices using the Korean Won currency format.

### 4.4 Free Delivery System

A free delivery threshold of ₩30,000 was implemented to automatically determine whether a customer qualifies for free delivery.

The system displays the remaining amount required to receive free delivery.

The delivery progress bar is calculated using:

    Progress = min((Subtotal / 30000) × 100, 100)

For example:

| Subtotal | Progress | Remaining Amount |
|---|---:|---:|
| ₩0 | 0% | ₩30,000 |
| ₩15,000 | 50% | ₩15,000 |
| ₩24,000 | 80% | ₩6,000 |
| ₩30,000 | 100% | ₩0 |
| ₩40,000 | 100% | ₩0 |

The progress value is limited to 100% using `Math.min()`.

When the subtotal reaches ₩30,000, the delivery fee becomes zero and the interface displays a free delivery message.

This provides immediate feedback and makes delivery costs transparent.

### 4.5 Browser Local Storage

Browser Local Storage is used to maintain cart and order history information.

| Storage Key | Purpose |
|---|---|
| teamTwoCart | Stores shopping cart items |
| teamTwoOrders | Stores previous order records |

JavaScript objects and arrays are converted into JSON strings using `JSON.stringify()` before being saved.

Stored information is retrieved using `JSON.parse()`.

The system validates stored cart items and uses error handling when loading or saving cart and order history data.

This allows customers to retain their cart and order history after refreshing the website when browser storage is available.

### 4.6 Account Integration

The Checkout page is integrated with the Account System developed by Member 4.

Customers can select one of two delivery information sources.

#### My Account

When a customer is logged in, the system retrieves the saved account information and automatically fills:

- Full name.
- Phone number.
- Email address.
- Delivery address.

Customers can review and edit the information before confirming their order.

When an order is confirmed using My Account, the updated phone number and delivery address are saved to the customer's browser-based account profile.

#### Other

Customers can manually enter different delivery information without using their saved account details.

When no account information is available, the system displays a warning message and switches the delivery information source back to Other.

The integration uses the following existing account storage keys:

| Storage Key | Storage Type | Purpose |
|---|---|---|
| thaitaste_demo_users | Local Storage | Retrieves saved account information |
| thaitaste_demo_session | Session Storage | Identifies the current logged-in user |

My contribution focuses on integrating this information into the Checkout process rather than implementing the registration and login system itself.

### 4.7 Form Validation

HTML and JavaScript validation are used together to prevent incomplete or invalid orders.

The validation process checks:

- Whether the cart contains food items.
- Whether required fields are completed.
- Whether the email address has a valid format.
- Whether the phone number matches the accepted pattern.
- Whether the name and address contain non-empty values.

The phone number is checked using a regular expression:

    /^\+?[\d\s()-]{7,20}$/

The system also uses:

- checkValidity()
- reportValidity()
- trim()

If the entered information is invalid, the system prevents order submission and provides feedback.

This improves data quality and reduces incomplete orders.

### 4.8 Order Creation and Confirmation

When the customer submits a valid order, the system creates a new order record.

Each order contains:

- Unique timestamp-based order ID.
- Order date and time.
- Selected food items.
- Item quantities.
- Subtotal.
- Delivery fee.
- Total price.
- Confirmed status.
- Account email, if available.

The order ID is generated using:

    "TT-" + Date.now()

The order date is stored using the ISO date format.

After the order is created:

1. The order record is saved to Local Storage.
2. The shopping cart is cleared.
3. The cart counter and stored cart are updated.
4. The delivery form is reset.
5. The checkout layout is hidden.
6. The order confirmation message is displayed.

The system does not process real payments or deliveries.

### 4.9 Previous Orders

The Previous Orders feature allows customers to review their completed demo orders.

Each order history card displays:

- Order ID.
- Order date and time.
- Order status.
- Food names.
- Food quantities.
- Item prices.
- Total order price.
- Order Again button.

New orders are inserted at the beginning of the order history array using `unshift()`.

Therefore, the most recent orders appear first.

Order history is filtered according to the current account email.

When no account is logged in, guest orders stored in the same browser are displayed.

The history section also provides Show and Hide functionality to reduce unnecessary screen space.

Delivery names, phone numbers, addresses, and special instructions are not stored in the order history records.

### 4.10 Reorder Functionality

The Order Again feature allows customers to add previously ordered food items back into the shopping cart.

The `reorder()` function performs the following operations:

1. Retrieves food items from the selected previous order.
2. Checks whether each item still exists in the current menu.
3. Uses the current menu information and prices when adding new cart entries.
4. Adds available items to the shopping cart.
5. Increases quantities when an item already exists.
6. Saves the updated cart.
7. Displays a toast notification.
8. Redirects the customer to the Cart page.

This feature improves convenience for returning customers.

### 4.11 DOM Manipulation

JavaScript DOM manipulation is used to dynamically generate and update interface elements without reloading the entire website.

The following methods are used:

| Method | Purpose |
|---|---|
| getElementById() | Retrieves specific HTML elements |
| querySelector() | Selects individual interface elements |
| querySelectorAll() | Selects multiple elements |
| createElement() | Creates cart and order history elements |
| appendChild() | Adds generated elements |
| replaceChildren() | Updates dynamically generated content |
| textContent | Displays text and calculated values |
| classList.toggle() | Updates visual states |
| setAttribute() | Updates accessibility attributes |

Using DOM manipulation allows the interface to respond immediately to customer actions.

### 4.12 Event Handling

JavaScript event listeners are used to handle customer interactions.

| Event | Functionality |
|---|---|
| click | Add food to the cart |
| click | Increase or decrease quantity |
| click | Remove food items |
| click | Proceed to Checkout |
| change | Select delivery information source |
| submit | Validate and confirm an order |
| click | Show or hide previous orders |
| click | Reorder previous food items |

The checkout form uses `preventDefault()` to prevent the default page submission behavior.

This allows JavaScript to validate and process demo orders directly in the browser.

### 4.13 JavaScript Array Methods

Several JavaScript array methods are used to manage cart and order information efficiently.

| Method | Purpose |
|---|---|
| find() | Finds an existing cart or menu item |
| filter() | Removes items and filters order history |
| reduce() | Calculates subtotal and total item quantity |
| map() | Copies cart items into an order record |
| forEach() | Processes cart items and previous orders |
| unshift() | Inserts the newest order at the beginning |

These methods improve code readability and reduce unnecessary repetitive logic.

### 4.14 Main JavaScript Functions

| Function | Description |
|---|---|
| isValidCartItem() | Validates stored cart items |
| formatPrice() | Formats prices in Korean Won |
| getSubtotal() | Calculates the cart subtotal |
| getDeliveryFee() | Calculates the delivery fee |
| getTotal() | Calculates the final order total |
| getDeliveryMessage() | Generates free delivery messages |
| updateDeliveryInformation() | Updates delivery information and progress |
| saveCart() | Saves cart information |
| updateCartCount() | Updates the cart counter |
| changeQuantity() | Changes the quantity of a selected item |
| removeItem() | Removes an item from the cart |
| renderCart() | Displays cart items and order summary |
| saveOrderHistory() | Saves previous orders |
| createOrder() | Creates a new order record |
| renderPreviousOrders() | Displays previous order records |
| reorder() | Adds available previous order items to the cart |
| getCurrentUser() | Retrieves current account information |
| clearDeliveryFields() | Clears delivery form fields |
| updateDeliverySource() | Handles My Account and Other selection |
| renderCheckout() | Displays checkout information |

### 4.15 Technical Justification

Vanilla JavaScript was selected to meet the project requirements without using external frontend frameworks.

Browser Local Storage provides a simple way to demonstrate persistent cart and order history functionality without requiring a database.

CSS Grid and Flexbox were used because they provide flexible and responsive layouts.

Dynamic DOM manipulation was used to update the interface immediately instead of reloading the entire webpage.

The implementation demonstrates how frontend technologies can be combined to simulate an interactive e-commerce ordering system.

---

## 5. Testing, Evaluation and Reflection

### 5.1 Testing Method

The Shopping Cart and Order System was manually tested in a web browser.

Testing focused on:

- Shopping cart functionality.
- Quantity management.
- Automatic price calculation.
- Delivery fee calculation.
- Free delivery progress.
- Checkout form validation.
- Account integration.
- Order confirmation.
- Previous order history.
- Reorder functionality.
- Browser storage persistence.
- Responsive layout.

The system was also tested as part of the integrated group website to verify its interaction with the Menu and Account sections.

### 5.2 Functional Testing Results

| No. | Test Case | Expected Result | Actual Result | Status |
|---:|---|---|---|---|
| 1 | Add food to cart | Selected food appears in cart | Item added correctly | Pass |
| 2 | Add duplicate food | Existing quantity increases | Quantity updated correctly | Pass |
| 3 | Increase quantity | Quantity and price increase | Values updated correctly | Pass |
| 4 | Decrease quantity | Quantity and price decrease | Values updated correctly | Pass |
| 5 | Remove food item | Selected item is removed | Item removed successfully | Pass |
| 6 | Empty cart | Checkout button is disabled | Button disabled correctly | Pass |
| 7 | Order below ₩30,000 | Delivery fee is ₩3,000 | Fee calculated correctly | Pass |
| 8 | Order of ₩30,000 or more | Delivery fee becomes zero | Free delivery applied | Pass |
| 9 | Delivery progress bar | Progress updates with subtotal | Progress updated correctly | Pass |
| 10 | Refresh website | Cart information remains available | Cart restored successfully | Pass |
| 11 | Select My Account | Saved information is filled automatically | Account information loaded | Pass |
| 12 | Select Other | Manual delivery input is available | Manual input worked | Pass |
| 13 | Submit incomplete form | Order submission is prevented | Validation worked | Pass |
| 14 | Confirm valid order | Success message is displayed | Demo order confirmed | Pass |
| 15 | View Previous Orders | Saved orders are displayed | History displayed correctly | Pass |
| 16 | Click Order Again | Available previous items return to cart | Items restored correctly | Pass |
| 17 | Show or Hide History | History visibility changes | Toggle worked correctly | Pass |
| 18 | Responsive layout | Layout adapts to screen size | Layout adjusted correctly | Pass |

### 5.3 Testing Summary

| Testing Result | Value |
|---|---:|
| Total Test Cases | 18 |
| Passed | 18 |
| Failed | 0 |
| Success Rate | 100% |

All listed test cases passed during manual testing.

The Shopping Cart and Order System performed as expected, including automatic price calculation, free delivery, checkout validation, account integration, and previous order management.

### 5.4 Testing Screenshots

#### Figure 1 – Shopping Cart

The Shopping Cart page demonstrates selected food items, quantity controls, remove buttons, and automatic price calculation.

<!-- Insert Shopping Cart screenshot here -->

#### Figure 2 – Free Delivery System

This screenshot demonstrates the free delivery feature when the order subtotal reaches ₩30,000.

<!-- Insert Free Delivery screenshot here -->

#### Figure 3 – Checkout Form

The Checkout page demonstrates delivery information fields, payment method selection, and the current order summary.

<!-- Insert Checkout screenshot here -->

#### Figure 4 – Account Integration

This screenshot demonstrates automatic delivery information filling when My Account is selected.

<!-- Insert Account Integration screenshot here -->

#### Figure 5 – Order Confirmation

The order confirmation page demonstrates successful demo order submission.

<!-- Insert Order Confirmation screenshot here -->

#### Figure 6 – Previous Orders

The Previous Orders section demonstrates saved order information and the Order Again feature.

<!-- Insert Previous Orders screenshot here -->

#### Figure 7 – Responsive Design

This screenshot demonstrates the responsive Cart or Order layout on a smaller screen.

<!-- Insert Responsive Design screenshot here -->

### 5.5 System Evaluation

The Shopping Cart and Order System successfully provides a complete frontend ordering workflow.

Automatic price calculation reduces manual calculation errors and provides customers with immediate feedback.

The free delivery progress bar improves transparency by showing how much additional spending is required to qualify for free delivery.

Account integration reduces repetitive data entry by allowing customers to reuse their saved delivery information.

Previous Orders and Order Again improve convenience for returning customers.

The responsive layout maintains usability across different screen sizes.

The system also integrates the Menu and Account sections into a consistent ordering experience.

### 5.6 Challenges and Solutions

| Challenge | Solution |
|---|---|
| Duplicate food items | Check existing item IDs and increase quantity |
| Incorrect price updates | Recalculate prices whenever cart data changes |
| Losing cart data after refresh | Save cart information using Local Storage |
| Free delivery calculation | Apply a fixed threshold of ₩30,000 |
| Incomplete delivery information | Implement HTML and JavaScript validation |
| Repetitive delivery information entry | Integrate saved account information |
| Managing previous orders | Store structured order records in Local Storage |
| Displaying unavailable previous items | Check previous items against the current menu |
| Different screen sizes | Implement CSS Grid, Flexbox, and media queries |
| Connecting different team components | Use consistent data attributes and storage keys |

### 5.7 Current Limitations

Although the system provides a functional ordering demonstration, it has several limitations.

- The website is a frontend-only student project.
- No backend server or central database is implemented.
- Cart and order history are stored in the customer's browser.
- Stored information may be lost when browser data is cleared.
- Cart and order information cannot be synchronized across devices.
- Guest order history is shared within the same browser.
- Account-based order filtering does not provide server-side authorization.
- Real online payments are not processed.
- Real restaurant orders and deliveries are not processed.
- Real-time inventory management is unavailable.
- Live delivery tracking is unavailable.
- Delivery address and phone number validation are limited.
- Client-side prices and stored data can be modified through browser developer tools.

These limitations are acceptable for a frontend demonstration but would need to be addressed before commercial deployment.

### 5.8 Future Improvements

The following improvements could be implemented in future versions:

- Backend server integration.
- Centralized database for customers and orders.
- Secure server-side authentication and authorization.
- Server-side price and inventory validation.
- Real online payment gateway integration.
- Real-time order status updates.
- Live delivery tracking.
- Restaurant order management dashboard.
- Discount coupons and promotional codes.
- Cross-device shopping cart synchronization.
- Improved phone number and address validation.
- Order cancellation functionality.
- More detailed order status management.
- Automated functional testing.

These improvements would help transform the current frontend demonstration into a production-ready online food ordering platform.

### 5.9 Personal Reflection

Through this project, I gained practical experience in developing an interactive online ordering system using HTML, CSS, and JavaScript.

I improved my understanding of:

- JavaScript event handling.
- DOM manipulation.
- JavaScript objects and arrays.
- Automatic price calculation.
- Browser Local Storage.
- Browser Session Storage.
- JSON data management.
- Form validation.
- CSS Grid and Flexbox.
- Responsive web design.
- Functional testing and debugging.

Integrating the Shopping Cart and Order System with the Menu and Account sections also helped me understand the importance of teamwork, consistent data structures, and communication between project members.

I learned that developing a functional website requires not only visual design but also careful consideration of user interactions, data management, validation, accessibility, and system reliability.

This project improved my frontend development and problem-solving skills and provided practical experience in developing an e-commerce ordering workflow.

---

## 6. Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and checkout forms |
| CSS3 | Styling and responsive layouts |
| Vanilla JavaScript | Cart management and order processing |
| CSS Grid | Two-column page layouts |
| CSS Flexbox | Component alignment and organization |
| Local Storage | Cart and order history persistence |
| Session Storage | Current account identification |
| JSON | Browser storage data conversion |
| Lucide Icons | Interface icons |
| Git | Version control |
| GitHub | Team collaboration and source code management |

---

## 7. Implementation Files

The following files contain the Shopping Cart and Order System implementation.

| File | Contribution |
|---|---|
| index.html | Shopping Cart structure, Checkout form, Order Summary, Previous Orders, and Order Confirmation |
| styles.css | Cart layout, quantity controls, checkout styling, delivery progress bar, order history, and responsive design |
| script.js | Cart management, price calculation, delivery fee calculation, account integration, form validation, order creation, order history, and reorder functionality |
| README.md | Documentation of the Member 3 implementation |

---

## 8. Individual Contribution

As Member 3, my main contributions to the Team Two project were:

- Designing the Shopping Cart page.
- Designing the Order and Checkout pages.
- Implementing Add to Cart functionality.
- Implementing quantity management and item removal.
- Developing automatic price calculations.
- Implementing the free delivery system.
- Developing the delivery progress bar.
- Implementing checkout form validation.
- Integrating checkout with the existing Account System.
- Implementing order creation and confirmation.
- Developing previous order history.
- Implementing reorder functionality.
- Managing cart and order data using browser storage.
- Implementing responsive Cart and Order layouts.
- Testing and debugging the ordering workflow.
- Integrating my assigned components into the group website.
- Preparing technical documentation for the Cart and Order System.

---

## 9. Conclusion

The Shopping Cart and Order System is an essential component of the Team Two online Thai food ordering website.

It connects the Menu and Account sections to provide a complete frontend ordering experience, from food selection and cart management to checkout, order confirmation, and previous order management.

The implementation demonstrates the practical application of semantic HTML, responsive CSS, JavaScript event handling, DOM manipulation, form validation, and browser storage.

The system meets its intended purpose as an interactive student web programming project.

With future backend, database, authentication, and payment integration, the current implementation could be extended into a more complete online food ordering platform.


#member4(까웅수산)

## Account and Login System

The Account and Login section allows users to create an account, log in, and access their personal dashboard.

### Features
- User registration with name, email, and password.
- Login using registered email and password.
- Password confirmation during registration.
- Password validation with a minimum length of 8 characters.
- Duplicate email checking to prevent multiple registrations with the same email.
- User dashboard displaying the registered name and email.
- Logout functionality.

### Technologies Used
- HTML
- CSS
- JavaScript
- Browser Local Storage
- Browser Session Storage
- Web Crypto API (SHA-256 password hashing)

## Contact Us Section

The Contact Us section provides restaurant information and allows visitors to submit messages through a contact form.

### Features
- Restaurant address and phone number.
- Contact email information.
- Restaurant opening hours.
- Contact form with name, email, and message fields.
- Required-field validation.
- Success message after form submission.
- Responsive layout for different screen sizes.

### Technologies Used
- HTML
- CSS
- JavaScript

## Implementation Files

The following files were modified or updated:

| File | Description |
|---|---|
| `index.html` | Account and Contact section structure |
| `style.css` | Styling for login, registration, dashboard, and contact sections |
| `script.js` | Registration, login, logout, and contact form functionality |
