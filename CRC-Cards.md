## Event

| Responsibility | Collaborators |
|----------------|---------------|
| Knows its poster |  |
| Knows its attendee limit|  |
| Knows its date|  |
| Knows its location|  |
| Knows its id|  |
| Knows its descprition|  |
| Knows its organizer information|  |
| Knows its QR Code for checking-in | QRCodeGenerator, Checkin|
| Allow upload and access all data from db | Firebase, Database|
| Build connection betweet its instance and its owner | User, Attendee|


## QRCodeGenerator

| Responsibility | Collaborators |
|----------------|---------------|
| Generates a unique QR Code for checking-in | Event, Checkin |
| Generates a unique promotion QR Code | Event, Checkin |

## Checkin

| Responsibility | Collaborators |
|----------------|---------------|
| Recognizes a QRCode and check-in to the corresponding event | Event |
| Allow upload and access all data from db | Firebase, Database |
| Allow data to be displayed on organizer's dashboard and UI| |Organizer, Activity, Fragement, Adapter|
| Allow real-time update ||Adatper|

## LocationTracking

| Responsibility | Collaborators |
|----------------|---------------|
| Knows the location of user | User |

## Profile

| Responsibility | Collaborators |
|----------------|---------------|
| Knows its profile picture |  |
| Edits / Removes its profile picture |  |
| Knows information such as name, homepage, and contact information |  |
| Edits information such as name, homepage, and contact information | Attendee |

## User

| Responsibility | Collaborators |
|----------------|---------------|
| Edits the option of enable or disable geolocation tracking for event verification | LocationTracking |

## Organizer

| Responsibility | Collaborators |
|----------------|---------------|
| Knows the events created | Event |
| Edits the events created (adding poster, changing information) | Event |

## Attendee

| Responsibility | Collaborators |
|----------------|---------------|
| Receive push notifications with important updates from the event organizers | Profile, Event |

## Administrator

| Responsibility | Collaborators |
|----------------|---------------|
| Knows all events | Event |
| Knows all profiles | Profile |
| Knows all images |  |
| Remove events | Event |
| Remove profiles | Profile |
| Remove images |  |

## Database
| Responsibility | Collaborators |
|----------------|---------------|
| Store all information about events | Event |
| Store all information about user profiles | Profile |
| Allow system to accquire or update data when needed | Organizer, Administrator |