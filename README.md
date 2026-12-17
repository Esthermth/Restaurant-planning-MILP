# Restaurant Planning with Python: What to Cook and What to Buy Each Week

A small project that uses Python and mathematics to help a restaurant plan how much to cook and how much to buy over 8 weeks, so that profit is as high as possible.  
Author: George Esther Chibueze  
Tools: Python, OR-Tools (SCIP solver), pandas, matplotlib, Google Colab  

## What is this project about?

Let's imagine you own a small restaurant. Every week you have to decide:
* How many plates of each dish to cook
* How much rice, chicken and oil to buy
* How much of those ingredients to keep in the store for next week

This is quite difficult because:
* Customers want different amounts each week
* Your supplier can only sell you a limited amount
* Storing food costs money
* Starting the cooking each day costs gas and labour

If you buy too little, customers leave without food.  
And if you buy too much, you waste money on storage.  
This project builds a mathematical model that finds the best plan for all 8 weeks at once. The method is called Mixed-Integer Linear Programming (MILP).

## Where did the idea come from?

My undergraduate project used linear programming to decide what a restaurant should cook in one month. That model looked at one period only.

This project goes further: it plans many weeks and keeps track of ingredients in stock.

## The restaurant in this project

The restaurant sells 3 dishes and uses 3 ingredients.

| Dish | Selling price |
| :--- | :--- |
| Jollof rice | ₦2,000 |
| Fried rice | ₦2,500 |
| Chicken | ₦1,700 |

| Ingredient | Price |
| :--- | :--- |
| Rice | ₦1,900 per kg (₦95,000 per 50 kg bag) |
| Chicken | ₦6,000 per kg |
| Oil | ₦2,800 per litre |

**Note: This is not data from a real restaurant.**
* The selling prices and ingredient prices are real market prices in Nigeria.
* Everything else (weekly demand, how much the supplier can sell, storage limits, setup cost and so on) is made up by me to look realistic.
* I made the supply of rice small in weeks 4 and 8, and the supply of chicken small in week 6. This forces the model to plan ahead.

You can find all the numbers in the file `restaurant_data.xlsx`. Feel free to change them and run the code again to test your own restaurant.

## How the model works.

### What the model decides each week
* How many plates of each dish to cook
* How much of each ingredient to buy
* How much of each ingredient to keep in store
* Whether to start cooking a dish that week (yes or no)

### What it tries to do

Make profit as big as possible:  
*Profit = money from sales – other plate costs – ingredients bought – storage cost – setup cost – penalty for customers not served*

### The rules it must follow
1. Each plate cooked or missed must add up to the demand.
2. Ingredients in store next week = what was in store + what you bought – what you used.
3. You cannot buy more than the supplier has.
4. You cannot store more than your store can hold.
5. You cannot cook for more minutes than the kitchen has.
6. You can only cook a dish if you pay its setup cost that week.

The last rule is why the model is "mixed-integer". The yes-or-no decision makes it harder than an ordinary linear programming problem.

## Results

| Plan | Total profit over 8 weeks |
| :--- | :--- |
| Plan ahead (buy extra and store it) | ₦4,369,760 |
| Only buy what each week needs | ₦3,954,240 |
| **Difference** | **₦415,520 (10.5% more)** |

**What the best plan does:**
* It serves every customer in all 8 weeks.
* It buys extra rice in weeks 3 and 7 (34 kg and 36 kg stored) so there is enough when the supplier runs low in weeks 4 and 8.
* It buys extra chicken in week 5 (14 kg stored) for week 6.

Planning ahead pays because the supplier is short in some weeks.

## What happens if things change? (Sensitivity analysis)

I changed one thing at a time and ran the model again.

| What changed | Profit | Change |
| :--- | :--- | :--- |
| Demand up 10% | ₦4,782,888 | +9.5% |
| Demand up 20% | ₦4,967,648 | +13.7% |
| Demand up 30% | ₦4,935,604 | +12.9% |
| Ingredient prices up 5% | ₦4,142,183 | –5.2% |
| Ingredient prices up 15% | ₦3,687,029 | –15.6% |
| Ingredient prices up 25% | ₦3,231,875 | –26.0% |
| Cooking time down 10% | ₦4,328,576 | –0.9% |
| Cooking time down 20% | ₦4,213,384 | –3.6% |
| Cooking time down 30% | ₦3,995,400 | –8.6% |
| Cooking time down 40% | ₦3,752,456 | –14.1% |

**What I learned:**
* **Ingredient prices matter the most.** Each 1% rise in prices lowers profit by a little over 1%.
* **More customers help, but only up to a point.** Profit with 30% more demand is lower than with 20% more. The most likely reason is that the supplier cannot sell enough rice in weeks 4 and 8, so extra customers cannot all be served.
* **The kitchen has spare time.** Profit only drops a little until cooking time is cut by about 20%.

## Limits of this project
* The data is simulated, not from a real restaurant.
* The model assumes demand is known in advance. Real demand is not.
* Prices stay the same for all 8 weeks.
* Food does not go bad in the store.
* Cooked food is not kept. Only ingredients are stored.
* Quantities are not bought in bags or crates. They can be any amount.

## How to run it by yourself
1. Open Google Colab (colab.research.google.com) and click **New notebook**.
2. Open the file `restaurant_planning.ipynb` from this project, or copy the code cells into your notebook.
3. Press the **play button** on each cell, from top to bottom.

You do not need to install anything on your computer.

## What I would do next
* Add uncertain demand, using different possible scenarios
* Add food that goes bad
* Add more dishes and more ingredients
* Try it with real data from a real restaurant

Thank you.
