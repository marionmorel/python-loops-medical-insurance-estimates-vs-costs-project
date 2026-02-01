# Python Loops: Medical Insurance Estimates vs. Costs Project
## Data Scientist: Analytics - Codecademy

You are interested in analyzing medical insurance cost data efficiently without writing repetitive code.

In this project, you will use your new knowledge of Python loops to iterate through and analyze medical insurance cost data.

Let's get started!

### Tasks

#### Creating a For Loop

1. First, let’s take a look at the three lists in <code>script.py</code>:

* <code>names</code> stores the names of seven individuals.
* <code>estimated_insurance_costs</code> stores the estimated medical insurance costs for the individuals.
* <code>actual_insurance_costs</code> stores the actual insurance costs paid by the individuals.

We want to calculate the average insurance cost each person paid. We’ll start by adding up all of the insurance costs.

Create a variable <code>total_cost</code> and initialize it to <code>0</code>.

2. Use a <code>for</code> loop to iterate through <code>actual_insurance_costs</code> and add each insurance cost to the variable <code>total_cost</code>.

3. After the <code>for</code> loop, create a variable called <code>average_cost</code> that stores the <code>total_cost</code> divided by the length of the <code>actual_insurance_costs</code> list.

4. Print <code>average_cost</code> with the following message:

```
Average Insurance Cost: <average_cost> dollars.
```

#### Using Range in Loops

5. For each individual in <code>names</code>, we want to determine whether their insurance cost is above or below average.

Write a <code>for</code> loop with variable <code>i</code> that goes from <code>0</code> to <code>len(names)</code>.

**Note**: If you run this loop it will return an error because there is currently no code inside of the loop. We’ll fix this in the next step.

6. Inside of the <code>for</code> loop, do the following:

* Create a variable <code>name</code>, which stores <code>names[i]</code>.
* Create a variable <code>insurance_cost</code>, which stores <code>actual_insurance_costs[i]</code>.
* Print out the insurance cost for each individual, with the following message:

```
The insurance cost for <name> is <insurance_cost> dollars.
```

7. Click “Save” to see the result.

You should see the insurance costs for each of the seven individuals in <code>names</code>. The <code>for</code> loop iterated through the entire list and printed out the insurance cost for each individual.

#### Conditions inside a Loop

8. Inside of the <code>for</code> loop, use <code>if</code>, <code>elif</code>, <code>else</code> statements after the <code>print</code> statement to check whether the insurance cost is above, below, or equal to the average. Print out messages for each case:

* When <code>insurance_cost</code> is higher than the average, print out the following:

```
The insurance cost for <name> is above average.
```

* When <code>insurance_cost</code> is lower than the average, print out the following:

```
The insurance cost for <name> is below average.
```

* Otherwise, print out the following:

```
The insurance cost for <name> is equal to the average.
```

9. Click “Save” to see the results.

You should see messages indicating the insurance cost for each of the seven individuals and where their insurance cost stands relative to the average.

#### Creating a List Comprehension

10. If you look closely at <code>actual_insurance_costs</code> and <code>estimated_insurance_costs</code>, you will notice that each of the actual insurance costs are 10% higher than the estimated insurance costs.

Using a list comprehension, create a new list called <code>updated_estimated_costs</code>, which has each element in <code>estimated_insurance_costs</code> multiplied by 11/10.

11. Print <code>updated_estimated_costs</code>.

You should see that the list now looks the same as <code>actual_insurance_costs</code>.

#### Extra

12. Congratulations! In this project, you used Python loops to iterate through and analyze medical insurance cost data.

As a data scientist, you want to be able to easily and efficiently go through data and perform analysis on that data without having to write repetitive code. Loops are a great place to start.

If you’d like extra practice with Python loops, here are some suggestions to get you started:

* Convert the first <code>for</code> loop in the code to a <code>while</code> loop.
* Modify the second <code>for</code> loop so that it also calculates how far above or below the average the estimated insurance cost is.

Happy coding!