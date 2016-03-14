# UC4: View Stock Information

**Scope**: Super Simple Stocks System

**Primary Actor**: Observer

**Stakeholders and interests**:
* **Observer**:
 * Wants to easily retrieve all available information on a single stock or a group thereof.
 * Wants access to metrics that enable him to quickly gauge the global beverage market.
* **Exchange**:
 * Wants to satisfy observer needs, while safeguarding investor needs.
 
**Preconditions**:
 
**Success Guarantee**: Observer obtains the required stock information.

#### Main Success Scenario
 1. Observer enters the symbol of the stock, which he wants information on.
 1. System validates entered symbol and retrieves all required data for corresponding stock.
 1. System calculates additional information, including the stock price.
 1. System displays required data to observer.

#### Extensions

**2a. Invalid stock symbol**:
 1. System signals validation error to observer.

**2b. System fails to retrieve some of the data**:
 1. System signals general error to observer.

**3a. System fails to calculate stock price**:
 1. System displays a message indicating failure in place of stock price.
