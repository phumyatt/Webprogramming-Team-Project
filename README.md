# Web Programming Group Project — Team Two

**Project:** Online Thai Food Ordering Website

| Member | Name | Student ID | Responsibility |
|---|---|---|---|
| 1 | 민 엉엉 소이 | 23101034 | Homepage and navigation |
| 2 | 아리운바타르 아리운볼 | 24101024 | Menu |
| 3 | 표먓되 | 23101222 | Cart and Order |
| 4 | 까웅수산 | 25101154 | Account and Contact |

## Shared Project Overview

The website provides a convenient way to browse Thai food, manage a cart and complete a simulated order. Its target users include university students, busy workers, guest customers and returning customers. The team uses HTML5, CSS3 and vanilla JavaScript, with a shared dark background, orange accents and responsive layouts. The project is frontend-only; no real payment, delivery or message transmission is provided.

### Sitemap and integration

```text
Home
├── Menu (Order Now / navigation Menu)
│   └── Cart → Checkout → Order Confirmation → Previous Orders → Cart
├── Cart
├── Order
├── My Account → Login / Register / Dashboard
├── Contact
└── Notifications (placeholder)
```

The menu supplies food data to the cart; the account section supplies saved delivery details to checkout. All members work with `index.html`, `styles.css` and `script.js`.

---

## Member 1 — Homepage Development (민 엉엉 소이)

### 1. Website Planning and Requirements Analysis

My main responsibility in this group project was developing the homepage for our online Thai food ordering website, Team Two. The main purpose of the homepage is to introduce the website to visitors, present its services, and provide easy navigation to other sections of the website.

I wanted the homepage to be simple, attractive, and easy to understand. Since this is a food ordering website, I decided to use a large food image, clear headings, and noticeable buttons to encourage visitors to explore the menu and place orders.

The homepage was designed mainly for customers who want to browse Thai food and order online without going through complicated steps.

### 2. HTML Structure and Content Design

I used semantic HTML elements to organize the homepage and make its structure easier to understand and maintain.

The main HTML elements I used include:

- `<header>` – Contains the website logo and main navigation menu.
- `<nav>` – Provides navigation links to Home, Menu, Cart, Order, My Account, and Contact.
- `<main>` – Contains the main content of the website.
- `<section>` – Organizes the homepage into the hero section and feature section.
- `<article>` – Separates the three main service features.
- `<footer>` – Displays the website copyright information and current date and time.

The homepage itself consists of two main parts. The first is the hero section, which introduces the online food ordering service with the heading "Order Your Favorite Thai Food Online", a short description, and one Order Now button linking to the Menu section. A separate Menu link is available in the navigation bar.

The second part is the feature section, which highlights three main advantages of the service: Fast Delivery, Fresh Ingredients, and Authentic Recipes.

I also included alternative text for the main food image to improve accessibility for users who rely on screen readers.

### 3. CSS Design and User Interface Development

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

### 4. JavaScript Functionality and Interactivity

Besides the HTML and CSS, I also worked on JavaScript functionality related to the website's navigation and footer.

One important feature is the navigation system. I used JavaScript to control which website section is displayed when users click the navigation links.

The `showPage()` function checks the URL hash and displays the corresponding section while hiding the other sections. It also updates the active navigation link so users can identify which page they are currently viewing.

I used the `hashchange` event listener to detect changes in the URL and automatically update the displayed section.

Another feature I implemented was the dynamic date and time in the footer. The `updateDateTime()` function uses JavaScript's `Date()` object to retrieve the current date and time. The `setInterval()` function updates this information every second.

I also added a notification message for the Notifications navigation link. Since the notification feature is not fully developed, clicking it currently displays a message saying that the feature is coming soon.

### 5. Testing, Evaluation and Reflection

During development, I focused on checking the homepage layout, navigation, and responsiveness.

The main areas that should be checked include:

1. Navigation: Clicking Home, Menu, Cart, Order, My Account, Contact, and Order Now should display the correct section.
2. Homepage Buttons: The Order Now button on Home and the Menu link in the navigation bar should direct users to the menu section.
3. Responsive Layout: The homepage should adjust its layout when viewed on desktop, tablet, and mobile screens.
4. Visual Elements: The background image, food image, icons, and buttons should display correctly.
5. Dynamic Footer: The date and time should update automatically every second.
6. Notifications: Clicking the notification icon should display the appropriate temporary message.

Overall, the homepage provides a clear introduction to the website and connects the different sections through a simple navigation system.

One limitation is that the notification feature is currently a placeholder rather than a fully functional notification system. In the future, it could be improved by connecting it to actual order updates.

#### Screenshot Evidence

![Figure 1: Homepage with Order Now and the updated navigation bar.](screenshots/homepage.jpg)

*Figure 1. Homepage with Order Now and the updated navigation bar.*

**Evidence limitation:** Mobile layout and footer screenshots were not supplied. Screenshots document visible interface states, not every functional test.


---

## Member 2 — Menu Development (아리운바타르 아리운볼)

### 1. Website Planning and Requirements Analysis

Inspired by Coupang Eats, the menu helps visitors quickly browse available food, read descriptions and start an order. The requirements are at least five items with names, prices, descriptions, images and ordering controls; show/hide descriptions; hover feedback; responsive layout; navigation to `#menu`; and additional search and filtering functionality. Six dishes are provided. The Add to Cart buttons connect to Member 3's cart logic.

### 2. HTML Structure and Content Design

The menu uses `<section id="menu">`, an `<h2>` heading and one `<article>` per dish. Each card contains an image with meaningful alt text, an `<h3>` name, price, details button, hidden description and Add to Cart button. The homepage Order Now button and navigation Menu link point to `#menu`. Consistent card structure, real keyboard-accessible buttons, logical headings, readable contrast and a labelled search input improve accessibility and maintainability.

### 3. CSS Design and User Interface Development

The menu uses CSS Grid with `repeat(3, minmax(0, 1fr))` on desktop, two columns at widths of 900px or less and one column at 600px or less. Images use `object-fit: cover`; Arial/Helvetica typography, bold names, orange prices, padding, rounded corners and spacing make cards easy to scan. Cards lift slightly on hover, and buttons change color to provide feedback.

### 4. JavaScript Functionality and Interactivity

Click listeners on `.details-btn` toggle the adjacent description, change the label between View Details and Hide Details, and update `aria-expanded`. The following simplified excerpt illustrates the core behavior:

```js
button.addEventListener("click", () => {
  description.hidden = !description.hidden;
  button.textContent = description.hidden ? "View Details" : "Hide Details";
  button.setAttribute("aria-expanded", String(!description.hidden));
});
```

`filterMenu()` normalizes the search text and matches dish names and the selected category. Input and click events update card visibility and the no-results message without reloading the page. The menu's data attributes provide the item ID, name, price and image to the cart. Plain JavaScript keeps the implementation compatible with the assignment requirements.

### 5. Testing, Evaluation and Reflection

| Test | Expected result | Result |
|---|---|---|
| Open menu | Menu section appears | Pass (reported) |
| Count dishes | At least five complete items | Pass (reported) |
| Toggle details twice | Description appears and disappears | Pass (reported) |
| Hover controls | Visual feedback | Pass (reported) |
| Search / category filter | Matching dishes appear | Verify separately |
| Mobile width | Single-column layout | Pass (reported) |

#### Screenshot Evidence

![Figure 2: Menu overview with category tabs and search.](screenshots/menu.jpg)

*Figure 2. Menu overview with category tabs and search.*

![Figure 3: Expanded food descriptions and Add to Cart controls.](screenshots/menu-details.jpg)

*Figure 3. Expanded food descriptions and Add to Cart controls.*

![Figure 4: Search for “tom” displays the matching Tom Yum Soup card.](screenshots/menu-search.jpg)

*Figure 4. Search for “tom” displays the matching Tom Yum Soup card.*

**Evidence limitation:** Mobile layout and separate category-filter results were not supplied. Screenshots document visible interface states, not every functional test.


The menu is easy to scan and interactions are simple. Its main limitation is that menu data is written directly in HTML. A future improvement is to move menu data into a JavaScript array or JSON file. Category tabs and cart persistence, proposed in the original draft, are already implemented in the integrated project.

**Reflection:** Working on the menu helped me understand how HTML, CSS and JavaScript fit together, including responsive grids and event listeners. Keeping cards consistent across screen sizes was a challenge addressed with `minmax()` and `object-fit: cover`. I also learned the importance of testing after changes.

---

## Member 3 — Shopping Cart and Order System (표먓되)

### 1. Website Planning and Requirements Analysis

I developed the cart and checkout workflow for customers reviewing food selections, entering delivery details and returning to previous orders. The requirements include adding and removing items, quantity adjustment, cart count, automatic totals, delivery fees, free-delivery progress, checkout validation, account integration, confirmation, order history, reordering and persistent browser storage. The workflow is shown in the shared sitemap.

### 2. HTML Structure and Content Design

The `#cart` section contains the dynamic `cart-items` container, quantity controls, removal buttons and an `<aside>` with the subtotal, delivery fee, total and checkout button. Continue Shopping links back to the menu.

The `#order` section contains a labelled delivery form for name, phone, email, address, optional instructions and Cash on Delivery. Customers choose My Account or Other. Previous Orders appears above Your Order in the sidebar. Successful submission displays a confirmation message and links to Home or order history.

Semantic sections, articles, forms and buttons organize the content. Required fields, autocomplete, image alt text, `aria-label`, `aria-expanded`, `aria-controls` and `role="status"` support accessibility and feedback.

### 3. CSS Design and User Interface Development

Cart and checkout use `grid-template-columns: minmax(0, 1.8fr) minmax(0, 1fr)` to place the items or form beside the summary. Flexbox aligns item images, quantity controls and price rows. At 900px or less the layout becomes a single column; cart content can wrap at smaller widths.

The shared Arial/Helvetica typography and dark/orange palette are supplemented with green success indicators and red removal controls. Highlighted totals, rounded cards, hover/focus feedback, a delivery progress bar, empty-cart messages, disabled checkout and collapsible history improve usability.

### 4. JavaScript Functionality and Interactivity

**Cart management:** Menu data attributes (`data-id`, `data-name`, `data-price`, `data-image`) supply item information. `find()` identifies duplicates and increases their quantity. `changeQuantity()` and `removeItem()` update the cart, while `renderCart()` and `updateCartCount()` refresh the DOM. Items are removed when their quantity reaches zero.

**Price and delivery:** `getSubtotal()` uses `reduce()` to sum price × quantity. `getDeliveryFee()` returns ₩3,000 for a non-empty cart below ₩30,000 and zero otherwise. `getTotal()` adds subtotal and delivery. The progress bar uses `Math.min(subtotal / 30000 * 100, 100)` and displays the remaining amount. For example, Pad Thai (₩12,000) and Green Curry (₩13,000) total ₩28,000 including delivery; increasing Pad Thai to two portions makes the subtotal ₩37,000 with free delivery.

**Persistence:** `teamTwoCart` and `teamTwoOrders` are stored in Local Storage using `JSON.stringify()` and `JSON.parse()`. Stored cart items are validated and storage errors are handled.

**Checkout integration:** My Account retrieves the current user through `thaitaste_demo_session` and `thaitaste_demo_users`, filling saved name, phone, email and address. Updated phone and address are saved to the profile when applicable. Other allows manual input; unavailable account information triggers a warning. Member 4 owns registration and login; my work connects that system to checkout.

**Validation and confirmation:** HTML required fields and JavaScript checks prevent empty-cart orders and invalid delivery details. The code uses `checkValidity()`, `reportValidity()`, `trim()` and phone pattern validation. A submit listener calls `preventDefault()` to process the demo locally. `createOrder()` records a timestamp-based ID, date, items, prices, status and account email when available. After saving, the cart and form are cleared and confirmation is displayed.

**Order history and reorder:** `renderPreviousOrders()` shows newest orders first, filters by account email or guest status, and supports Show/Hide. `reorder()` checks items against the current menu, adds available items, merges quantities and returns the customer to the cart. New cart entries use current menu prices. Delivery names, phone numbers, addresses and notes are not included in order history records.

**Technical justification:** Click, change and submit listeners connect user actions to DOM updates through methods such as `createElement()`, `replaceChildren()` and `textContent`. Array methods (`find`, `filter`, `reduce`, `map`, `unshift`) simplify data management. Browser storage and vanilla JavaScript support a persistent interactive demonstration without a server.

### 5. Testing, Evaluation and Reflection

The original report records the following manual browser tests:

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

**Reported result:** 18/18 passed (100%).

#### Screenshot Evidence

![Figure 5: Cart with two Tom Yum Soups and one Green Curry; subtotal ₩41,000 and free delivery.](screenshots/cart.jpg)

*Figure 5. Cart with two Tom Yum Soups and one Green Curry; subtotal ₩41,000 and free delivery.*

![Figure 6: Checkout with account autofill, previous orders and Order Again controls.](screenshots/checkout-history.jpg)

*Figure 6. Checkout with account autofill, previous orders and Order Again controls.*

![Figure 7: Successful demo order confirmation with links to Home and Previous Orders.](screenshots/order-confirmation.jpg)

*Figure 7. Successful demo order confirmation with links to Home and Previous Orders.*

**Evidence limitation:** Below-threshold cart, validation error, reorder result and mobile screenshots were not supplied. Screenshots document visible interface states, not every functional test.


Automatic calculations reduce manual errors, the progress bar makes delivery costs transparent, account autofill reduces repetitive entry, and reorder improves convenience. Duplicate items, persistence and team integration were addressed through consistent item IDs, storage keys and dynamic rendering.

**Limitations and improvements:** Browser data can be cleared or modified, guest history is shared within the same browser, and account filtering is not server-side authorization. There is no cross-device synchronization, real inventory, payment, delivery tracking or robust address verification. Future improvements include a backend/database, secure authentication, server-side price validation, payment integration, order status/cancellation, coupons and automated testing.

**Reflection:** I gained experience with event handling, DOM manipulation, JSON, browser storage, form validation, responsive layouts and debugging. Integrating the menu and account sections taught me the importance of consistent data structures and teamwork.

---

## Member 4 — Account and Contact System (까웅수산)

### 1. Website Planning and Requirements Analysis

The Account section allows users to register, log in and access a personal dashboard. Requirements include password confirmation, an eight-character minimum, duplicate-email prevention, profile display and logout. The Contact section provides restaurant address, phone, email and opening hours, and a form for visitor messages.

### 2. HTML Structure and Content Design

The Account section organizes login and registration forms, dashboard information and profile fields. The Contact section separates restaurant information from a form containing name, email and message fields. Labels, required inputs and feedback messages support clear form interaction. Both sections are reachable from the shared navigation.

### 3. CSS Design and User Interface Development

The account and contact sections follow the shared dark/orange theme, with rounded containers, readable text, styled form fields and focus feedback. The contact layout uses CSS Grid (`1fr 1.2fr`) and Flexbox for vertical form controls; at 768px or less it changes to one column. Account padding also adjusts at this breakpoint.

### 4. JavaScript Functionality and Interactivity

Registration validates the name, password length, matching passwords and duplicate email. The Web Crypto API hashes passwords with SHA-256 for the demo. Local Storage retains registered user records and Session Storage identifies the current user. Login compares the entered credentials against saved records; DOM updates display the dashboard or error messages. Logout removes the session. The dashboard also supports saved phone and address details used by checkout.

The contact form uses required-field validation and displays a success message after submission. Form submit and button click listeners control the interface without a backend. Browser storage demonstrates account functionality, but it is not production-grade authentication.

### 5. Testing, Evaluation and Reflection

The original Member 4 report describes the features but does not provide individual test results. The following checks should be recorded by the member:

| Test | Expected result | Result |
|---|---|---|
| Register valid account | Dashboard opens | To verify |
| Short or mismatched password | Registration rejected | To verify |
| Duplicate email | Registration rejected | To verify |
| Login valid / invalid credentials | Dashboard / error message | To verify |
| Logout | Session cleared | To verify |
| Contact required fields | Incomplete submission prevented | To verify |
| Submit valid contact form | Success message appears | To verify |
| Mobile layout | Forms remain usable | To verify |

#### Screenshot Evidence

![Figure 8: Login form with email and password fields.](screenshots/login.jpg)

*Figure 8. Login form with email and password fields.*

![Figure 9: Registration form with password confirmation.](screenshots/register.jpg)

*Figure 9. Registration form with password confirmation.*

![Figure 10: Account dashboard with saved delivery information.](screenshots/account.jpg)

*Figure 10. Account dashboard with saved delivery information.*

![Figure 11: Contact information and message form.](screenshots/contact.jpg)

*Figure 11. Contact information and message form.*

**Evidence limitation:** Validation errors, contact submission success and mobile screenshots were not supplied. Screenshots document visible interface states, not every functional test.


**Evaluation and future improvements (editorial suggestions for member review):** The account and contact sections provide a convenient demonstration of form interaction. Browser-only authentication and simulated contact submission limit real-world use. A backend, secure password storage and actual message delivery would improve the system. Personal reflection should be completed by Member 4.