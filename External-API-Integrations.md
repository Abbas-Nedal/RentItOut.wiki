
# External API Documentation

The RentItOut platform utilizes an external currency exchange API to support multi-currency payments. This functionality allows users to make payments in their preferred currency, which is then converted to USD for standardized processing. 

## Currency Conversion API

### Overview
The currency conversion is powered by the [Exchange Rate API](https://www.exchangerate-api.com/), which provides real-time exchange rates for global currencies. In RentItOut, this service is accessed through the `convertCurrency` function, which fetches the exchange rate from the API and converts an amount from one currency to another.

### Environment Setup
To use the currency conversion service, set up the following environment variable:
- **`EXCHANGE_RATE_API_KEY`**: Obtain an API key from Exchange Rate API and store it in the `.env` file.

Example `.env` entry:
```plaintext
EXCHANGE_RATE_API_KEY=your_api_key_here
```

### API Base URL
The base URL for the API requests is constructed as:
```
https://v6.exchangerate-api.com/v6/${EXCHANGE_RATE_API_KEY}/latest
```

## `convertCurrency` Function

### Purpose
The `convertCurrency` function retrieves exchange rates from the API and performs the conversion. The function only fetches the full exchange rate list once per `fromCurrency`, caching it locally for efficiency.

### Function Parameters
- **`fromCurrency`** (`string`): The source currency code (e.g., "USD").
- **`toCurrency`** (`string`): The target currency code (e.g., "EUR").
- **`amount`** (`number`): The amount to convert.

### Return Value
- Returns a `Promise<number>` containing the converted amount in the target currency.

### Usage Example
```javascript
const { convertCurrency } = require('./convertCurrency');

async function exampleConversion() {
    try {
        const convertedAmount = await convertCurrency("USD", "EUR", 100);
        console.log(`Converted amount: ${convertedAmount} EUR`);
    } catch (error) {
        console.error("Conversion error:", error.message);
    }
}

exampleConversion();
```

### Error Handling
If an error occurs, the function logs it and throws the error for handling by the caller. Common errors include:
- **API fetch failure**: Occurs when the response is unsuccessful or the status is not OK.
- **Unsupported currency**: Triggered if the `toCurrency` is not in the API’s conversion rates.
- **API error**: Catches specific API errors (e.g., invalid key, rate limit exceeded).

## Application in Payment Initialization

The `convertCurrency` function is used in the `initializePayment` controller to handle payments in various currencies. Here’s an outline of how it integrates with the payment flow:
