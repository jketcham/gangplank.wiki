# notes and ideas

### overall goal

Create a web app for Gangplank Chandler to help organize stuff. Offer something to community members that they can easily contribute too and learn from.

### open source stack

- docker
- nginx
- MongoDB
- redis
- Let's Encrypt

- python3
- gunicorn
- falcon
- PyMongo

### app resources

- users
- groups/meetups
- events
- rooms (reservations)
- tasks (community tasks and delegation)
- bulletin board (like the literal one in the hallway)

### possible use cases

- manage user controllable email reminders about events and topics they subscribe to
- post "verified" events to social media, slack, etc

#### models

- user
  - name
  - email
  - website
  - bio

- event
  - name
  - description
  - date
  - location
  - creators
  - status : verified/unverified, distinction given by a "trusted" user so
             that event can be posted to social media and email reminders

- room
  - name
  - description
  - location
  - capacity
  - resources (TV, desks/tables, etc)

- reservation
  - room
  - start/end time
  - owner

_ideas_

- topic/tag
  - name
  - subscribers : [user]

- group
  - name
  - description
  - admins/owners
  - moderators (v2?)