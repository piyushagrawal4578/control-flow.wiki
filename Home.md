# break
A break statement is used to terminate  the loop immediately .When a break statement is encountered inside a loop , the loop iteration stops there. Generally, we use break after giving the condition in code using the if statement.

We can use break statements in any loop(for, foreach, forever, do-while, while, do-while,), for terminating the execution of a loop. It is always used inside the loop. The break statement ends the loop immediately when it is encountered.

**Syntax**:

`break;`

![Untitled Diagram-Page-2 drawio (7)](https://user-images.githubusercontent.com/110447788/188217463-43cce549-5553-4479-a9bc-80cf1dc923a1.png)



**lab link**

**lab output link**



# Continue

The continue statement is used to skip the current iteration of a loop. We can use continue statement inside any types of loops such as for, while, and do-while loop. Basically continue statements are used in the situations when we want to continue the loop but do not want the particular iteration in the loop.

Using continue, we can skip the current iteration of a loop and jumps to the next iteration of the loop immediately

**Syntax**:

`continue;`

![Untitled Diagram drawio (21)](https://user-images.githubusercontent.com/110447788/188217507-6a489d74-1924-441d-b2b3-e4aa5c9c1de1.png)



**lab link**

**lab output link**

# case 

The case statement allows us to execute the code for the particular case expression. This will give the proper structure for a long code and decrease the complexity of the code also.   
 Case statement evaluates a given expression and based on the evaluated value(matching a certain condition), it executes the statements associated with it. Basically, it is used to perform different actions based on different conditions.

**Syntax:**

        case(condition)
        condition_1: Statements ;
        condition_2: Statements ;
        ...........
        conditon_N: Statements;
        endcase

**lab link**

**lab output link**

There are three updates for the case statement in the system Verilog and these are -

1. unique case  
2. unique0 case  
3. priority case  

## 1. unique case

In unique case, if all the case condition is false, it will display a warning (no match is found for the case statement ) with no error.  
If all the conditions are true or more than one condition is true, it will read the first right or matched case condition and will display the output with one warning and no error.

**Syntax :**

      unique case(condition)
      condition_1: Statements ;
      condition_2: Statements ;
      ............
      conditon_N: Statements;
      endcase

**lab link**

**lab output link**

## 2. unique0 case

In unique0 case, if all the case condition is false, it will not display a warning with no error .   
If all the conditions are true or more than one condition is true, it will read the first right or matched case condition and will display the output with one warning and no error.

**Syntax :**

       unique0 case(condition)
       condition_1: Statements ;
       condition_2: Statements ;
       ...........
       conditon_N: Statements;
      endcase


## 3. priority case  

In this type of case statement, if more than one case condition is true, it will display the output without giving any error with no warning.

**Syntax :**  

             unique0 case(condition)
             condition_1: Statements ;
             condition_2: Statements ;
             ...........
             conditon_N: Statements;
             endcase

            