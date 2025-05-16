# Wireframe
## Home page
The picture underneath is the wireframe prototype, and shows the design for how the home page would look like. The home page displays information such as the latest incidents, and the danger levels of said incident. Furthermore, it also provides information on what the user should do before, under or after a crisis situation.

<img width="444" alt="Screenshot 2025-05-15 at 09 24 13" src="https://github.com/user-attachments/assets/9168b10e-e93c-4cb2-b7c4-7291f92f5511" />

The final design of the home page stayed true to the original wireframe with minimal change, which was a deliberate choice to maintain. 
<img width="1727" alt="Screenshot 2025-05-15 at 09 49 20" src="https://github.com/user-attachments/assets/bf230e1e-88b6-4a20-8f6b-8d9e4c3127e4" />
<img width="1728" alt="Screenshot 2025-05-15 at 09 49 27" src="https://github.com/user-attachments/assets/472d99bc-22ab-4da4-9089-c8cdd6f99bec" />





## Login Page
This is the wireframe prototype of the login page for both admin and regular users. The page includes information such as E-mail address, and password. The design is simple, and sleek making the user experience better. It was intended for the login page to be different than the rest of the web application pages, as this would not overload the user with too much information when logging in.

<img width="441" alt="Screenshot 2025-05-15 at 09 36 28" src="https://github.com/user-attachments/assets/7ae825d0-459e-4d1e-8927-6a8c5242a04a" />

The final design of the login page stayed true to the original wireframe with minimal change, which was a deliberate choice to maintain.
<img width="1726" alt="Screenshot 2025-05-15 at 09 45 58" src="https://github.com/user-attachments/assets/19ec85e6-42b4-412d-858b-0db6e2778bfe" />

## 2FA Authentication Page
This is the 2FA Authentication page for whenever an admin logs in.

<img width="443" alt="Screenshot 2025-05-15 at 09 59 24" src="https://github.com/user-attachments/assets/573fe52d-9c38-4df2-baa7-d966aea54e40" />

The final design of the 2FA Authentication page stayed true to the original wireframe with minimal change, which was a deliberate choice to maintain.

![image](https://github.com/user-attachments/assets/0a4656b2-d3c0-4c59-8748-b6e14d7df978)


## Map Page

This is the prototype Map page, users can see critical zones for any incident based on the color of the danger level. The icons also shows the user any close-by shelters, heart starters or hospitals.

<img width="447" alt="Screenshot 2025-05-15 at 10 27 50" src="https://github.com/user-attachments/assets/7740ce29-c33f-47cc-a2ea-78d78d132229" />

The final design of the Map page stayed true to the original wireframe with some changes.

![kart](https://github.com/user-attachments/assets/9e6fd4cd-e24e-49cf-8a30-52450337febd)



## Inventory Page
This is the prototype detailed page for the inventory. The user may search for food, water, medicine or other items such as tools. The page allows the user to edit, and save what food, water they want to remove or add to the inventory. The page also filters based on the user wants to see, for example if they click on the food icon they will only get food options shown. 

<img width="447" alt="Screenshot 2025-05-15 at 10 04 50" src="https://github.com/user-attachments/assets/e4723b90-a78c-42c7-9a46-19610f5338b8" />

The final design of the Inventory page stayed true to the original wireframe with minimal changes.

![inventory](https://github.com/user-attachments/assets/ef0d8796-be37-44e9-b0a3-24e01238839c)

## Household Owner Page
The prototype page shown below is the Household Owner Page. It is designed to give household owners full control over managing their household and its members.
For example, the admin can transfer ownership to any other user, accept or decline membership requests, view pending invitations or send new invitations to add members.

<img width="441" alt="Screenshot 2025-05-15 at 10 05 21" src="https://github.com/user-attachments/assets/52f671bb-b37a-448a-8185-184f0d1e5e20" />

The final design of the Household Owner page stayed true to the original wireframe with minimal changes.

![household](https://github.com/user-attachments/assets/2f7ffc3f-c35c-4679-b596-ff921de7fa4d)


## Admin Dashboard Page
This is the prototype of the Admin Dashboard Page, designed for users with administrative privileges. It allows admins to view any active incidents, manage different crises by creating, updating, or resolving them, and edit newsletters to communicate important updates to users. 

<img width="446" alt="Screenshot 2025-05-15 at 10 05 49" src="https://github.com/user-attachments/assets/2eafd55a-8082-4fbf-bad3-a961ec613cc7" />

The final design of the Admin Dashboard page stayed true to the original wireframe with minimal changes.

![dashboard](https://github.com/user-attachments/assets/146477e8-3f57-4d37-8de0-af921237b298)

## Overview Wireframe
Here you can see how detailed our wireframe was, which not only made it faster and more efficient to code due to having the design layed out. But it also made it easier to implement logic, as everyone already knew how the web application would look like.

<img width="504" alt="Screenshot 2025-05-16 at 11 51 32" src="https://github.com/user-attachments/assets/5dafbb4e-7bf6-4a0a-b944-b3b70026ef51" />



# User Test Wireframe

## User Test 1
### What is the first thing you notice on the homepage?
- First impression: Clear crisis scenario with clearly visible map.
- Suggestions:
  - Reduce text amount or use a dropdown/accordion to hide parts.
  - Temperature display looks outdated or retro like the 90s.


### Task: Explore News Section
- Navigation between news articles is intuitive.

### Task: Explore Before – Under – After Pages
- Content is clear and informative. The user really liked the Before-Under-After section and found it easy to navigate forward through the steps.
- Suggestions:
  - Add a **back button** on all information pages.
  - Show progress with a step indicator.
  - Navigation becomes easier once the user understands the visual step indicator.

### Task: Explore Map Section
- Filter box is clear and design looks good.
- Suggestions:
  - Include info boxes for crisis markers.

### Task: Explore Inventory

- The user is trying to understand the content and functionality of the inventory section.
- Some buttons didn’t work in the Figma prototype, but she could navigate the parts that did.
- **Editing:** Unclear what editing means. The user can check off items but isn’t sure about the intention. Unsure if checking the item means that it is used or consumed?
- **Adding:** Clicking the **"+" icon** opens a popup box, which felt intuitive and clear for adding new items.
- Suggestion:
  - Clarify the purpose of checkboxes and the distinction between "editing" and "marking as used."

### Task: Explore News and Crisis Situations (Admin Functionality)

- The user expected a visual change when entering "edit" mode. As it is now, it's not obvious that editing is enabled. This is due to all three states (edit, add, delete) being part of the same Figma screen.  
- Suggestion:
  - Split editing, adding, and deleting into separate pages for better understanding and 
    usability.
- The user understood she could control and edit news flow.
- Suggestion:
  - The interface should have a clear "Edit" button that redirects to a separate page for 
    editing.
- Turning a news item into a crisis: the user understood this functionality. Once clicked, the item should become visually highlighted and appear on the homepage for regular users.

### Task: Explore Map and Crisis Management

- The user understood the purpose and could interact with info boxes easily for adding a new crisis. She found these pages to be well designed and intuitive.
- The map markers were not very intuitive. It works, but requiring navigation back to the admin panel through the navbar felt tedious.

### Admin Panel Design

- The layout is clear and easy to understand.
- Suggestion:
  - Make it visually obvious that more information is available further down the page by scrolling.

### Household
- The address field looks like a search field.
- Unclear why you can search for other households while in one.
- Difference between "My Inventory" and "Household Inventory" is unclear.
- Suggestions:
  - Remove the word **"my"** from the navbar to avoid confusion.
  - Split functionality more clearly (e.g., separate "leave", "edit", "delete" buttons from main content).
  - Better visual structure and button consistency across pages.
  - Household overview should focus on address, members, and shared inventory.
  - "Search for household" should be on a separate page.
  - Ownership transfer and household switching were understood.

## User Test 2


### What is the first thing you notice on the homepage?
- The homepage felt clean and modern. The user immediately noticed the map, and understood that the application was about handling crisis scenarios.
- The content was easy to interpret and well structured.

### Task: Explore News Section
- The user was able to navigate through news articles without any issues.
- The layout was clear, and each article was easy to distinguish.

### Task: Explore Before – Under – After Pages
- The user liked the navigation flow and found it easy to understand which stage they were in.
- The visual indicators helped them know where they were in the process.
- They found the content relevant and informative.

### Task: Explore Map Section
- The user interacted with the map without any confusion.
- The filters were understandable and useful.
- Map markers were explored, and information was accessed as expected.
- Suggestion:
  - Moving or interacting with markers could be made more visible or easier to understand.

### Task: Explore Inventory
- The user found the interface for adding items intuitive.
- They understood how to check off items and interact with the inventory.
- Navigation through available options worked well.
- Suggestion:
  - Adding items like food could be made more visible or accessible in the UI.

### Task: Explore News and Crisis Situations (Admin Functionality)
- The user understood how to edit and manage news articles.

### Task: Explore Crisis Management
- The user was able to add and view crisis events.
- They explored the info boxes and understood their purpose.
- All components worked as expected.

### Admin Panel Design
- The user described the admin panel as organized and easy to navigate.
- They could switch between different admin features without confusion.

### Household
- The user understood the household management.
- They were able to add and explore household related functionality.

## User Test 3


### Task: Explore News Section
- The user was able to open and read news articles without difficulty.
- They understood the timeline and purpose of the updates.

### Task: Explore Before – Under – After Pages
- The user liked the concept of being guided through different stages.
- They followed the steps without problems and found the step indicators helpful.
- The titles and text made it clear what actions should be taken at each step.

### Task: Explore Map Section
- The user found the map visually appealing and easy to use.
- They interacted with the filters and found them responsive.

### Task: Explore Inventory
- The user understood how to view their inventory and mark items as used.
- Adding new items worked smoothly.

### Task: Explore News and Crisis Situations (Admin Functionality)
- The user was able to access the admin tools and edit news articles.
- They understood how to publish, edit, and mark articles as crisis events.

### Task: Explore Crisis Management
- Info boxes appeared correctly and were understood.
- Overall, the user found this feature well implemented and felt confident using it.

### Admin Panel Design
- The admin panel was described as structured and simple to understand.

### Household
- They could view members, and interact with the household settings.
- Overall, the user found the household functionality useful and well integrated.

### Alignment with Product Owner Expectations
The product owners felt that the end result aligned well with what was expected and discussed during the planning meetings. The team was good at following the product owners’ priorities, and were very satisfied with the final product. In addition to being impressed by the team's work capacity throughout the process.

### Conclusion
After three rounds of user testing, the application has proven to be functional, intuitive, and aligned with stakeholder expectations. The team delivered a complete and usable solution within scope.

