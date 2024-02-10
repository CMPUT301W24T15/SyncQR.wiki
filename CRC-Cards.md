## CRC Cards
### Event
| Responsibility | Collaborators |
|----------------|---------------|
| Know event details (time, location, description) | Organizer, Attendee |
| Manage attendee list | Attendee |
| Generate and manage event QR code | QRCodeGenerator |
| Track attendee check-ins | CheckinSystem |
| Generate promotional QR code | QRCodeGenerator |
| Display event map and check-in locations | LocationTracking |

### QRCodeGenerator
| Responsibility | Collaborators |
|----------------|---------------|
| Generate QR code for event check-ins | Event |
| Generate QR code for promotions | Event |

### CheckinSystem
| Responsibility | Collaborators |
|----------------|---------------|
| Validate QR code for event check-ins | Event, QRCodeGenerator |
| Register attendee check-ins | Event, Attendee |

### LocationTracking
| Responsibility | Collaborators |
|----------------|---------------|
| Track and display locations of event check-ins | Event, Attendee |

### Profile
| Responsibility | Collaborators |
|----------------|---------------|
| Store user profile information | User |
| Manage user preferences | User |

### User
| Responsibility | Collaborators |
|----------------|---------------|
| Register and manage account | Profile |
| Participate in events | Event, Organizer, Attendee |

### Organizer
| Responsibility | Collaborators |
|----------------|---------------|
| Create and manage events | Event |
| Communicate with attendees | Attendee |

### Attendee
| Responsibility | Collaborators |
|----------------|---------------|
| Register for events | Event |
| Check-in to events | Event, CheckinSystem |

### Administrator
| Responsibility | Collaborators |
|----------------|---------------|
| Oversee system operations | User, Organizer, Attendee |
| Manage user roles and permissions | User |




































































































































