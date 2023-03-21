Assume you are a data scientist at Target, and are given this data to analyze and provide some insights and recommendations from it.

What does ‘good’ look like?

1.Import the dataset and do usual exploratory analysis steps like checking the structure & characteristics of the dataset

2.Data type of columns in a table

3.Time period for which the data is given

4.Cities and States of customers ordered during the given period

In-depth Exploration:

5.Is there a growing trend on e-commerce in Brazil? How can we describe a complete scenario? Can we see some seasonality with peaks at specific months?

6.What time do Brazilian customers tend to buy (Dawn, Morning, Afternoon or Night)?

7.Evolution of E-commerce orders in the Brazil region:

8.Get month on month orders by states

9.Distribution of customers across the states in Brazil

10.Impact on Economy: Analyze the money movement by e-commerce by looking at order prices, freight and others.

11.Get % increase in cost of orders from 2017 to 2018 (include months between Jan to Aug only) - You can use “payment_value” column in payments table

12.Mean & Sum of price and freight value by customer state

13. Analysis on sales, freight and delivery time

14.Calculate days between purchasing, delivering and estimated delivery

15.Find time_to_delivery & diff_estimated_delivery. Formula for the same given below:

time_to_delivery = order_purchase_timestamp-order_delivered_customer_date

diff_estimated_delivery = order_estimated_delivery_date-order_delivered_customer_date

Group data by state, take mean of freight_value, time_to_delivery, diff_estimated_delivery

16.Sort the data to get the following:

Top 5 states with highest/lowest average freight value - sort in desc/asc limit 5

Top 5 states with highest/lowest average time to delivery

Top 5 states where delivery is really fast/ not so fast compared to estimated date

17.. Payment type analysis:

Month over Month count of orders for different payment types

Count of orders based on the no. of payment installments