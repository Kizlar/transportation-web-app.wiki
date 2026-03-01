# Development Structure

The project is divided accross team members according to system roles and functional areas to ensure clear responsibility boundries and smooth module integration.

Each team member owns a specific functional area of the backend application:

- Authentication & Security
- Public Services (Routes & Stops)
- Passenger Operations
- Adiministrative Management

This approach allows each member to focus on a complete feature set, from controller layer to database interaction, reducing overlap and merge conflicts.

---

## Authentication & Security

### Responsible Team Member
Ayça Görgülü | aycagorgulu07@gmail.com | [github.com/aycagorgulu](https://github.com/aycagorgulu) | [linkedin.com/ayça-görgülü](https://www.linkedin.com/in/ay%C3%A7a-g%C3%B6rg%C3%BCl%C3%BC-a589a7327/)

### Scope
Manages system-wide security rules and protects restricted endpoints.

### Responsibilities
- User authentication logic
- Security configuration
- Role-based access control
- Protecting restricted endpoints

---

## Public Services (Routes & Stops)

### Responsible Team Member
İnci Öcal | in0000ci@gmail.com | [github.com/in0000ci](https://github.com/in0000ci) |  [linkedin.com/inci-öcal](https://www.linkedin.com/in/inci-%C3%B6cal/)

### Scope
Implements endpoints accessible without authentication.

### Responsibilities
- Route listing and search
- Stop listing and search
- Route details
- Schedule access

---

## Passenger Operations

### Responsible Team Member
Mina Özdoğan | minazdgn203@gmail.com | [github.com/minaozdogan](https://github.com/minaozdogan) | [text](url)

### Scope
Handles all passenger-specific operations and user-owned data.

### Responsibilities
- Passenger profile management
- Email management
- Card creation and top-up

---

## Administrative Management

### Responsible Team Member
Duru Yıldırım | [text](url) | [text](url) | [text](url)

### Scope
Manages system-level administrative functionality and driver-specific endpoints.

### Responsibilities
- CRUD operations for operational entities
- Assignment management
- Driver vehicle access
- Administrative operations