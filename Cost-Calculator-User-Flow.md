# Website User Flow
### Link to the website [here](https://meerkat.monread.com/)
## Purpose Of The Website

The website helps a business understand whether its current software tools are costing too much money, creating too much complexity, or causing unnecessary friction.

The main goal is to encourage the visitor to complete a short cost check and then speak with Monread about Zoho One.

## Simple User Journey

### 1. Visitor Arrives On The Home Page

The visitor lands on the home page and sees a clear message:

**See where your systems are costing time, money, and momentum.**

From here, they can:

- Start the cost check
- Learn more about Zoho One
- View the apps included in Zoho One

The most important action is:

**Check your costs**

### 2. Visitor Answers The Calculator Questions

The visitor works through three steps:

1. Select how many people use business systems in the company.
2. Choose a Zoho One plan and billing option.
3. Select the software tools the business currently uses.

Once enough information is selected, the visitor can click:

**Reveal my results**

### 3. Visitor Sees Their Results

The website shows a results window with a simple summary.

The visitor can see:

- Estimated yearly cost of their current software
- Estimated yearly Zoho One cost
- Potential yearly saving
- A complexity score showing how difficult their current software setup may be to manage

This helps the visitor understand the possible value of moving to a more connected system.

### 4. Visitor Chooses The Next Step

After viewing the results, the visitor is encouraged to take the next step:

**Explore your Zoho options**

This takes them to the contact page.

### 5. Visitor Completes The Contact Form

On the contact page, the visitor is asked to share their details so Monread can follow up.

They enter:

- First name
- Last name
- Email address
- Company name
- Mobile number, if they want to provide it
- A message, if they want to add more detail

They then click:

**Start the conversation**

### 6. Monread Receives The Enquiry

The form sends the visitor's details to Zoho CRM.

If the form is sent successfully, the visitor sees a confirmation message.

If something is missing or incorrect, the website shows a clear message so the visitor can fix it.

## Flow Diagram

```mermaid
flowchart TD
  A["Visitor lands on home page"]
  A --> C["Answers cost checker questions"]
  C --> D["Clicks Reveal my results"]
  D --> E["Views estimated costs, savings, and complexity"]
  E --> F["Clicks Explore your Zoho options"]
  F --> G["Completes contact form"]
  G --> H{"Is the form complete?"}
  H -->|Yes| I["Details are sent to Monread"]
  H -->|No| J["Visitor fixes missing details"]
  J --> G
  I --> K["Monread follows up"]
```

## Key Pages

| Page | What It Does |
| --- | --- |
| Home | Introduces the cost check and encourages the visitor to start |
| Cost Check | Lets the visitor estimate current software costs and complexity |
| Results | Shows the visitor their estimated cost, saving, and complexity score |
| Contact | Collects the visitor's details so Monread can follow up |

## Main Actions

| Button | Purpose |
| --- | --- |
| Check your costs | Starts the cost checker |
| Reveal my results | Shows the visitor their estimate |
| Explore your Zoho options | Sends the visitor to the contact page |
| Start the conversation | Submits the contact form |

## Desired Outcome

The ideal journey is:

**Home page -> Cost check -> Results -> Contact form -> Monread follow-up**

By the end of the flow, the visitor should understand their current software costs more clearly and feel ready to speak with Monread about Zoho One.
