## Review API Endpoints Implementation
### Routes
The review API allows users to manage reviews for rented items:
- **POST /reviews**: Add a review for an item.
- **PUT /reviews/:review_id**: Update an existing review.
- **GET /reviews/:item_id**: Retrieve all reviews for a specific item.
- **DELETE /reviews/:review_id**: Delete a review.

### Controller Functions
The review controller manages the logic for adding, updating, retrieving, and deleting reviews, ensuring that users can only review items they have rented.
