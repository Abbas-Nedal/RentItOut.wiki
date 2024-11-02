# Data Validation for User Creation and Updates

To maintain data integrity, I set up validation rules for user account creation and updates. Using `express-validator`, each field is validated to ensure secure and correct data entry:

## Validation Rules for Account Creation
- **Name**: Must be a non-empty string.
- **Email**: Must be a valid email address format.
- **Password**: Must be at least 8 characters long, containing at least one uppercase letter, one number, and one special character.
- **Phone Number** (optional): Validates only if a mobile phone number is provided.
- **Address** (optional): Must be a non-empty string if provided.

## Validation Rules for Account Update
- **Email**: Validates only if provided, ensuring proper email format.
- **Password**: Same criteria as account creation but only validated if updated.

This approach ensures that only properly formatted data is submitted during account creation or updates, maintaining data security and consistency.
