# Hotel Search Results Assessment

## Scenario

You are building the hotel search results experience for a hotel PMS system.

Assume a backend API already exists and returns hotel data as JSON.  
All required data can be found in the provided **`hotels.json`** file.

---

## Page 1: Search Page (Minimal)

### Requirements

- One input field  
  - Example: **“Search destination”**
- One button  
  - Label: **“Search”**

### On Submit

- Navigate to the search results page
- Pass the search query (e.g. `Paris`)

> There are no styling expectations for this page beyond basic usability.  
> The primary focus of this assessment is the **Search Results Page**.

---

## Page 2: Search Results Page (Primary Focus)

### Header

- Display the search query clearly at the top of the page

**Example:**

**Hotels in Paris**

---

## Hotel Card (Core of the Task)

Each hotel should be displayed as a **card**.

The **design, layout, and visual hierarchy** of this card are a key part of the assessment.

### Each hotel card must include:

---

### 1. Image Gallery

- Display multiple hotel images
- The user should be able to either:
  - Scroll
  - Swipe
  - Click through images

**Implementation is up to you**, for example:
- Simple horizontal scrolling
- Navigation buttons
- Basic JavaScript
- Alpine.js
- Livewire

---

### 2. Hotel Information

- Hotel name
- Star rating
- Review count

> Clear visual hierarchy matters here.  
> We want to see how you choose to present this information.

---

### 3. Top Amenities

- Display **3–5 amenities**
- Icons or text are both acceptable

---

### 4. Pricing & Offers

- **If a hotel has an offer:**
  - Display the original minimum price **struck through**
  - Display the offer price as the **main price**

- **If no offer exists:**
  - Display the minimum price normally

---

### 5. Call to Action

- A **“Check availability”** button
- This button should **stand out visually**

---

### 6. Favorite / Save Action

- Each hotel card should include a **favorite icon**
- The icon should:
  - Be clickable
  - Visually indicate its state
- When favorited:
  - The icon should turn **red**

---

## Notes & Expectations

- Our main stack is Laravel, we therefore expect you to create a Laravel project for this assessment
- You will present and explain your work once you are through
- This assessment is designed to take **40–60 minutes**
- You are **not expected** to finish everything perfectly

### Focus on:

- Layout
- Visual hierarchy
- Code clarity

Consider how the layout behaves on **smaller screens**  
(full responsiveness is **not required**).

---

## Technology Choices

You may choose any frontend approach you’re comfortable with, including but not limited to:

- Blade
- Blade Components
- Alpine.js
- Livewire
- Vanilla JavaScript

---

## Final Note

We are particularly interested in:

- Your **design decisions**
- How you **structure frontend code** in a Laravel environment
- How you **balance clarity, usability, and time constraints**