# Problem Statement

##Index
* [Requirements](#requirements)
* [Constraints & Notes](#constraints-and-notes)
* [Table1. Sample data from the Global Beverage Corporation Exchange](#table1-sample-data-from-the-global-beverage-corporation-exchange)
* [Table2. Formula](#table2-formula)

### Requirements
Provide working source code that will:

1. For a given stock,
 1. calculate the dividend yield
 2. calculate the P/E Ratio
 3. record a trade, with timestamp, quantity of shares, buy or sell indicator and price
 4. calculate stock price based on trades recorded in past 15 minutes
2. Calculate the GBCE All Share Index using the geometric mean of prices for all stocks

### Constraints and Notes
1. Written in one of these languages:
  * Java, 
  * C#, 
  * C++, 
  * Python
2. No database or GUI is required, all data need only be held in memory
3. Formulas and data provided are simplified representations for the purpose of this exercise

### Table1. Sample data from the Global Beverage Corporation Exchange
| Stock Symbol | Type | Last Dividend | Fixed Dividend | Par Value |
| :----------- | :--- | ------------: | -------------: | --------: |
| TEA | Common    | 0  |    | 100 |
| POP | Common    | 8  |    | 100 |
| ALE | Common    | 23 |    | 60  |
| GIN | Preferred | 8  | 2% | 100 |
| JOE | Common    | 13 |    | 250 |
*All number values in pennies*

### Table2. Formula
|     | Common | Preferred |
| --- | :---: | :---: |
| Dividend Yield | Last Dividend / Stock Price | ( Fixed Dividend * Par Value ) / Stock Price |
| P/E Ratio | Stock Price / Last Dividend | N/A |
| Geometric Mean | ![Geometric Mean](assets/Geometric Mean.png) |  |
| Stock Price | ![Stock Price Formula](assets/Stock Price Formula.png) | ![Stock Price Formula](assets/Stock Price Formula.png) |
*tp and tq are the price and quantity respectively of a trade i*
