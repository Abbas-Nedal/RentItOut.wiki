## Logistics API Endpoints Implementation
### Routes
Logistics-related endpoints are responsible for managing delivery information:
- **POST /logistics**: Create logistics information for a rental.
- **PUT /logistics/:rental_id**: Update logistics details.
- **DELETE /logistics/:rental_id**: Delete logistics information.
- **GET /logistics/:rental_id**: Retrieve logistics details for a rental.

### Controller Functions
The logistics controller ensures that each rental can only have one associated logistics entry and handles all operations related to logistics.
