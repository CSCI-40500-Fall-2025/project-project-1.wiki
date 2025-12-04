The machine learning component recommends time slots based on users' saved events. It looks at previous events' datetimes and recommends available time slots based on preferred days and hours. It enhances the users' experience by making scheduling faster, offering likely-good times so users don't have to inspect their calendar manually.

The machine learning component exists as a Flask microservice. How it works:
- Accepts a JSON of users' existing events
- Extracts dates and times (hour, day of the week, etc.) from the events]
- Determines user's preferences of days and hours based on existing events
- Iterates hourly slots between a range and filters out time slots that overlap existing events
- Does heuristic scoring based on preferred hours, preferred days, closeness to average hour, and weekend preference. Top N slots are returned as recommendations.

Integration:
User events to be inputted into the model is fetched via getUserEvents() from calendarServices.ts. A function in the frontend client (getTimeSlotRecommendations() in mlServices.ts) then calls the Flask endpoint. User events to be inputted into the model is fetched via getUserEvents() from calendarServices.ts. The UI displays the outputted recommendations in a dialog. Clicking a recommended time slot sets form fields and opens the calendar dialog where the user can create an event with the selected time. 

<img width="1268" height="1258" alt="image" src="https://github.com/user-attachments/assets/f6cda784-57bd-4fc2-88c2-b434e2923c2e" />

<img width="1277" height="1237" alt="image" src="https://github.com/user-attachments/assets/0c3b5e88-25d0-48f5-bc72-4a1725c89bc7" />

Challenges:
At first, the model was recommending time slots that overlapped with existing events. Had to change some of the base rules to include filtering out times that are already taken. 



