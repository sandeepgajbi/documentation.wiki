**Value at Risk (VaR)** is a statistical measure used to assess the potential loss in value of a portfolio, asset, or investment over a specified time frame, given normal market conditions and at a specific confidence level. It quantifies the maximum expected loss that an investment portfolio might experience over a given period with a certain probability. VaR is widely used in risk management to understand and control the level of financial risk an institution or investor faces.

### Key Components of VaR:
1. **Time Horizon**: The period over which the risk is assessed, such as one day, one month, or one year.
2. **Confidence Level**: The probability that the actual loss will not exceed the VaR estimate. Common confidence levels are 95%, 99%, and 99.9%.
3. **Loss Amount**: The dollar amount, percentage, or other measure of loss that the portfolio is expected to not exceed within the specified confidence level and time frame.

For example, a VaR of $1 million at a 99% confidence level over one day means that there is a 1% chance the portfolio could lose more than $1 million in a single day, under normal market conditions.

### Methods of Calculating VaR:
1. **Historical Simulation**:
   - Uses historical price data to simulate how a portfolio would have performed under past conditions.
   - Calculates VaR based on actual past returns.
  
2. **Variance-Covariance (Parametric) Method**:
   - Assumes that returns are normally distributed.
   - Uses the portfolio’s mean and standard deviation to calculate potential losses.

3. **Monte Carlo Simulation**:
   - Uses computational algorithms to simulate a wide range of possible future price paths.
   - Calculates potential losses based on a large number of simulated scenarios.

### Example of a VaR Calculation:
Let’s say you have a portfolio valued at $10 million, with a 1-day VaR at a 99% confidence level calculated as $200,000. This means:
- Over one day, there is a 1% chance the portfolio will lose more than $200,000.
- In other words, you expect to lose $200,000 or less 99% of the time.

### Uses of VaR:
- **Risk Management**: To assess potential losses and determine if the risk level is within acceptable limits.
- **Capital Allocation**: To allocate capital reserves based on potential risk exposure.
- **Performance Evaluation**: To compare the riskiness of different investments or portfolios.

### Limitations of VaR:
- **Normal Market Conditions**: VaR assumes markets are functioning normally and does not account for extreme events or "black swan" scenarios.
- **Distribution Assumptions**: In methods like variance-covariance, VaR assumes normally distributed returns, which may not reflect reality.
- **Does Not Predict Maximum Loss**: VaR only indicates the potential loss up to a certain confidence level and does not provide information about losses beyond that level.

Despite its limitations, VaR remains a widely used tool for assessing and managing financial risk due to its simplicity and the clear quantifiable metric it provides.

Here’s how you can calculate Value at Risk (VaR) using both the **Historical Simulation** and **Variance-Covariance** methods, with examples for each approach:

### 1. Historical Simulation Method

The **Historical Simulation** method calculates VaR by looking at past returns of a portfolio. It uses historical data to simulate how a portfolio would perform under those past conditions. The process involves ordering past returns and finding the loss at the desired confidence level.

#### Steps:
1. **Collect Historical Data**: Gather historical returns for the portfolio over a specific period (e.g., daily returns over the last year).
2. **Sort Returns**: Arrange the returns from the worst to the best.
3. **Determine the Percentile**: Identify the return that corresponds to the desired confidence level.
4. **Calculate VaR**: The VaR is the loss that corresponds to this percentile.

#### Example:
- **Portfolio Value**: $1 million
- **Confidence Level**: 95%
- **Historical Returns**: Suppose you have daily returns for the past 100 days, ordered from lowest to highest.

If we are using a 95% confidence level, we are concerned with the worst 5% of returns. For 100 days, this corresponds to the 5th worst return.

- **Step-by-Step**:
  - Sort the returns from smallest to largest.
  - Identify the 5th percentile return.
  - Suppose the 5th worst return (loss) is -2%. For a $1 million portfolio:

    ![image](https://github.com/user-attachments/assets/af4dd35e-b00a-4831-ab6d-de86ab015fcb)

  - This means, at a 95% confidence level, the portfolio could lose up to $20,000 in one day.

### 2. Variance-Covariance Method

The **Variance-Covariance** method (also called the Parametric method) assumes that returns are normally distributed and uses the portfolio's mean and standard deviation to calculate VaR.

#### Steps:
1. **Calculate Mean and Standard Deviation**: Obtain the average (mean) and standard deviation of the portfolio’s returns over a specific period.
2. **Select Confidence Level**: Find the corresponding Z-score for the desired confidence level.
   - For 95% confidence, Z = 1.65
   - For 99% confidence, Z = 2.33
3. **Calculate VaR**: Use the formula:

![image](https://github.com/user-attachments/assets/9090b174-ca8f-40c3-b470-77b3f250a27f)

#### Example:
- **Portfolio Value**: $1 million
- **Mean Daily Return**: 0.05% (0.0005)
- **Daily Standard Deviation**: 1.5% (0.015)
- **Confidence Level**: 95% (Z = 1.65)

- **Step-by-Step**:
  - Compute the potential loss:

![image](https://github.com/user-attachments/assets/31dc147f-3fb1-4a9b-a788-28e4db9cc12d)

  - The result indicates that, with a 95% confidence level, the portfolio could lose up to $24,250 in one day under normal market conditions.

### Summary:
- **Historical Simulation**: Uses actual past returns and finds the percentile loss based on historical data, providing a direct view of potential loss.
- **Variance-Covariance**: Uses statistical measures of mean and standard deviation, assuming a normal distribution to estimate potential loss.

Each method has its advantages and limitations, with **Historical Simulation** being more data-driven and intuitive but reliant on past market conditions, while **Variance-Covariance** is quicker but assumes normal distribution, which may not capture extreme events accurately.



A **coherent risk measure** is a type of risk measure that satisfies a specific set of mathematical properties, making it a reliable and consistent way to assess financial risk. These properties, known as the **axioms of coherence**, ensure that the risk measure is both mathematically sound and practically meaningful. Coherent risk measures are widely used in risk management because they provide a robust framework for evaluating and comparing risks.

### Axioms of a Coherent Risk Measure

![image](https://github.com/user-attachments/assets/233f742d-51a0-44fc-9b08-ab914cc927a6)

### Why Coherent Risk Measures Are Important

Coherent risk measures provide a consistent way to evaluate risk across different scenarios and ensure that the risk measure reflects reasonable economic principles, such as the benefit of diversification and proportional scaling. These properties make coherent risk measures particularly useful for comparing risks and making decisions in financial risk management.

### Examples of Coherent Risk Measures

- **Expected Shortfall (ES)**, also known as Conditional Value at Risk (CVaR), is a coherent risk measure. It considers not just the VaR level but also the average loss beyond that level, capturing tail risk more effectively.
- **Variance** is generally not a coherent risk measure because it does not satisfy the sub-additivity property.
- **Value at Risk (VaR)** is **not** always coherent because it can violate the sub-additivity property under certain conditions (e.g., for non-normal distributions).

Coherent risk measures are preferred in scenarios where risk managers want to ensure the measure adheres to principles like diversification benefits and scaling, making them more robust and theoretically sound for assessing risk.