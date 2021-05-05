Welcome to the h-appy-server-clone wiki!

# H-Appy

## The activity finder

---

## Planning

Theme:

- Menu theme - size of activity categorised by course (nibble / main ...)
- further categorised by type of activity

Purpose:

- Find interesting things to do
- Improve mental health
- Avoid defaulting to unhealthy or unproductive uses of time

Interactions:

- Sign-up / in / out (maybe not needed?)
- Select likes and dislikes
- ( Week / meal plan ) - how many activities per week / type of activities
- You can filter the suggestions for the day
- Generate idea - click button to generate activity idea
- Mark activities as done
- Rate activities - ratings visible for users
- Enter location
- Map - show activities nearby
- Stretch goal - show relevant results for suggested activity e.g. movie listings
- Run / walk generation API
- Accessibility score for each activity
- Activities stored in our backend DB

Platform
- Mobile: iOS + Android

Tools

- React Native
- Node.js
- Express
- MongoDB Atlas

MVP

- Open App and see Menu of activities
- Choose activities based on ‘size’
- See activities based on filter - Nibbles / Main Meals / Desserts

To do

- Need to choose starting menu items

## User Stories

### MVP
```
As a user,
I want to see a list of activities,
So that I find an activity to do.

As a user,
I want the activities to be organised by size,
so that I can choose an activity suitable for the time I have spare.
```

### Additional features
```
As a user, 
I want to see a dessert category for indulgent activities
so that I can treat myself.

As a user,
I want each activity to have a description,
So that I can better understand an activity. 

As a user,
I want the app to have a slick UI,
So that it is easy and enjoyable to use.

As a user,
I want to be able to search for activities
So that I can quickly find an activity without looking through the entire list.

As a user,
I want to be able to filter my search by category cost and accessibility,
So that I can find activities that suit my specific needs.

As a user,
I want to be able to add activities to my favourites,
So that I can save activities I'd like to do later.
```

## Workflow:

- 2 day sprints
- Always work on branch, no pushing to master
- All PR merges require review from 2 other team members
- Clear, communicative commit messages
- Linting - Prettier
- Set up CI - Circle or travis
- Stretch goal - Deploy to heroku
- Testing - TDD & BDD
- Choose a testing framework (Jest & Mocha)
- Documentation - Readme, Wiki to document learning
- Choose a Scrum-Master every day - responsible for driving the meetings forward

## Meeting check-list

- Review our tickets and features for the day
- Choose pairs
- Allocate tickets

## Daily Schedule

- 9:30 - Stand ups
- 9:45 - Go time!
- 9:45 - 13:00 morning pairing sessions
- 14:00 - 17:00 afternoon pairing sessions 
- 17:00 - Retro

## Project Schedule

- 8 Days until Demo day
- 6 Days to make features
- Wednesday next week - feature freeze, refactoring
- Thursday next week demo practice
- Friday next week - demo day