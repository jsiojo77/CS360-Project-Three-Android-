# CS360-Project-Three-
StockPilot is a straightforward inventory tool for small warehouse teams who need to see what's in stock and where it's stored. I recommend starting with a controlled pilot at a workplace. Right now, each account and its inventory live on a single device, so every pilot user should have their own dedicated work device. 
**Requirements, goals, and user needs**
StockPilot is a simple inventory app for small warehouse teams who need to know what is on hand and where to find it. It lets a user create a private on-device account, log in, and manage a list of parts. They can search by name, SKU, or location, adjust quantities, and edit or remove records. An optional text alert can fire when an item hits zero stock. The goal was a fast, uncluttered tool that replaces the "spreadsheet shuffle." It was designed for associates who count and move stock, supervisors who check availability, and administrators who handle training and setup.
**Screens, features, and user-centered design**
The app needed four main pieces:

A login and account creation screen
A searchable inventory grid
An item form for adding and editing records
A zero-stock alert

I kept users in mind by leading with their daily task and building only what that task required. The grid shows what is on hand at a glance. Search by name, SKU, or location gets a worker to an item quickly. The alert is optional, and inventory stays fully usable if SMS permission is declined. The design worked because each screen has one clear job, and the app never blocks the core workflow.
**Coding approach**
I built the app in small steps and confirmed each one worked before starting the next. Login and account creation came first, then the parts database, the grid, the add and delete buttons, and finally the SMS alerts. Because the essentials came first, the riskiest feature had a stable base under it. In future projects I can reuse this by planning in layers, building the core function first, and leaving extras for the end.
**Testing**
I ran the app on the Android emulator (Android 15, API 35) after every step. Testing continuously meant that when something broke, I knew it was in the part I had just added, so I could find it quickly instead of digging through the whole app. It matters because small problems caught early don't become hard-to-trace failures later. It also showed me that the SMS feature behaved differently from the rest of the app because of its permission rules.
**Innovation to overcome a challenge**
The biggest challenge was SMS. Google Play restricts direct SMS permissions, and an inventory app isn't a messaging app, so the alert may not qualify for a public release. I handled this by requesting the permission only when a user turns on zero-stock texts, not at first launch, and by making sure a denial leaves everything else working. For a public version, I would replace direct sending with an in-app notification or a user-initiated message composer. I also recommended a controlled workplace pilot to work around the single-device storage limit.
**Component where I demonstrated my skills**
I was most successful with the zero-stock alert and its permission handling. It required me to build the feature, make it optional, and design a fallback so the app still works without it. I also researched Google's policy and planned an alternative path for public release. The question ended in "......", so I assumed it asks why and what skills you showed. If your prompt asks about a different component, such as the database or grid, tell me and I'll rewrite this one.
