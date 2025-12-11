We completed task 1 for this deliverable.

### 2. Description
The machine learning component recommends time slots based on users' saved events. It enhances the users' experience by making scheduling faster, offering likely-good times so users don't have to inspect their calendar manually. With the enhancement of the component in this deliverable, the user doesn't even have to manually input an event--our product will add the event for the user based on the output of the ML component. 

The machine learning component exists as a Flask microservice. How it works:
* Accepts a JSON of users' existing events
* Extracts dates and times (hour, day of the week, etc.) from the events]
* Determines user's preferences of days and hours based on existing events. Also extracts semantic features based on title and description of the event the user is creating.
* Determines the best duration for the event based on similar existing events. 
* Scores each time slot based on preferred hours, preferred days, closeness to average hour, weekend preference, duration, and type of event.

### 3. How it differs from previous deliverable
This time, the ML component also extracts the title and description of existing events to determine the best time frame for a new event. Let's say the user wants to block off the calendar for sleeping and they have slept 6 hours previously, then the machine learning component will recommend a 6 hour time frame for sleeping. 
Instead of the user having to choose a time slot, the product will automatically create an event with the best recommended time slot that the machine learning component outputs. 

### 4. Integration
In ml-service/app.py, we define our core ML model, TimeSlotRecommender Class. It's key methods are:
* extract_text_features(title, description): Extracts semantic features based on the title and description the user is trying to make. Some semantic features include:
  * Is it a meeting, social event, exercise, work?
  * Is it urgent?
* predict_duration_from_history(title, description, existing_events): This method allows the model to learn from user's past events to determine the best duration to recommend for the event the user is trying to correct. It calculates word overlap similarity between current and existing events, weighs durations by similarity score, and returns weighted duration average of similar past events. 
* score_slots(available_slots, preferences, title, description, duration_hours): Uses LogisticRegression model trained on past events to predict which time slot the user would accept. Time and day preferences are taken into account. If the user historically accepts meetings at 2 pm, there will be higher scores for 2 PM slots. The duration and semantic features from the previous methods are also taken into account. "Urgent" events might score higher for immediate/next day slots. 

API endpoints (app.py):
* recommend_timeslots(): Calls all of the methods above to output recommendations for the users.
* log_accepted_recommendations(): Saves the event with the recommended time the user chose to a CSV to be used for continuous learning.

Training (train.py): There are two models that are trained. 
The first model uses logistic regression to determine the probability that a time slot will be accepted. It will give the time slot a label: 0 = rejection and 1 = acceptance. It uses temporal features (hour, is_weekend, duration_hours) and text-based features (event type and time preference) to determine this probability. 
The second model uses random forest regression to determine the duration for a particular event. It uses text-based features because it trains on existing events with similar titles and descriptions. 

Frontend integration:
User events to be inputted into the model is fetched via getUserEvents() from calendarServices.ts. A function in the frontend client (getTimeSlotRecommendations() in mlServices.ts) then calls the Flask endpoints. User events to be inputted into the model is fetched via getUserEvents() from calendarServices.ts. On the SchedulePage/index.tsx, there is a handler to get recommendations and the output of that is used in the auto-create handler to automatically add an event for the user. 

### Challenges
One challenge we faced was not the machine learning model itself, but its integration with the rest of the application. We were unable to add events through the machine learning service because there were errors in the way tokens were being handled in the backend, so we had to use a different approach. Instead of having the machine learning service call the backend, we had the frontend call the backend directly after gettig the recommendation. 

Another challenge was determining how we could do different durations based on what kind of event the user is trying to make. In the previous deliverable, all the time slots being recommended were of one hour intervals. We first tried integrating the duration prediction into the same model we had in the previous deliverable (TimeSlotRecommender class), but we realized we had to break it down into two models because it was two separate problems and needed two separate solutions. Time slot selection is a classification/ranking problem where we identify the probability of a time slot being rejected or accepted while predicting duration of an event is a regression problem. 


