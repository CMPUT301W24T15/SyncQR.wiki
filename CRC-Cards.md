## CRC Cards

### Event

| Responsibility                                     | Collaborators                               |
|----------------------------------------------------|---------------------------------------------|
| Know event details (title, description, time)      | Organizer                                   |
| Generate and know its QR code for check-in         | QRCodeGenerator                             |
| Track and list attendees checked in                | Attendee                                    |
| Promote event with a QR code                       | QRCodeGenerator                             |
| Show event location and attendee check-ins on map  | LocationTracking                            |
| Track number of check-ins per attendee             | Attendee                                    |

### QRCodeGenerator

| Responsibility                             | Collaborators                  |
|--------------------------------------------|--------------------------------|
| Generate QR code for event check-in        | Event                          |
| Generate QR code for event promotion       | Event                          |

### CheckinSystem

| Responsibility                         | Collaborators                  |
|----------------------------------------|--------------------------------|
| Validate QR code and check in attendee | Event, Attendee                |

### LocationTracking

| Responsibility                         | Collaborators                  |
|----------------------------------------|--------------------------------|
| Track and show locations of check-ins  | Event                          |

### Profile

| Responsibility                         | Collaborators                  |
|----------------------------------------|--------------------------------|
| Store user information (name, email)   | User                           |
| Store event attendance history         | User, Event                    |

### User

| Responsibility                         | Collaborators                  |
|----------------------------------------|--------------------------------|
| Register and manage profile            | Profile                        |
| Attend events, check in via QR code    | Event, CheckinSystem           |

### Organizer

| Responsibility                         | Collaborators                  |
|----------------------------------------|--------------------------------|
| Create and manage events               | Event                          |
| Review event attendance and analytics  | Event                          |

### Attendee

| Responsibility                         | Collaborators                  |
|----------------------------------------|--------------------------------|
| Check in to events                     | Event, CheckinSystem           |
| View personal event history            | Profile                        |

### Administrator

| Responsibility                         | Collaborators                  |
|----------------------------------------|--------------------------------|
| Oversee system, manage users and events| User, Organizer, Event         |
