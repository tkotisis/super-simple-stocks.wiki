# UC1: Trade

**Scope**: Super Simple Stocks System

**Primary Actor**: Investor

**Stakeholders and interests**:
* **Investor**:
 * Wants to quickly buy or sell stock with minimal effort.
 * Wants to be notified of order acceptance or rejection.
 * Wants to be notified of successful trade completion.
 * Wants proof of transaction.
* **Exchange**:
 * Wants to efficiently and securely handle and record all transactions.
 * Wants to safely handle and recover from all errors.
* **Observer**:
 * Wants to easily retrieve all available information on a single stock or a group thereof.
 * Wants access to metrics that enable him to quickly gauge the global beverage market.
* **Government Agencies**:
 * Want to have access to transaction records.
 
**Preconditions**: Investor is identified and authenticated.
 
**Success Guarantee**: Trade is recorded. Investors participating in the trade (buyer and seller) and observers are notified.

#### Main Success Scenario
 1. Investor places an order for a specific stock, stipulating its type (buy or sell), along with the price and quantity of the stock.
 1. System records and validates order. System returns order id to investor.
 1. System matches order with another order or the opposite type. System records trade and notifies investors who placed the two matched orders.

#### Extensions

**2a. Invalid order**:
 1. System signals validation error and rejects order.

**2b. System fails to record valid order**:
 1. System signals general error to investor.

**3a. No matching order is found**:
 1. System places order in the order book.
 1. System notifies investor who placed the order.