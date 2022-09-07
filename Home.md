# break
A break statement is used to terminate the loop immediately. When a break statement is encountered inside a loop, the loop iteration stops there. Generally, we use break after giving the condition in code using the if statement.

We can use break statements in any loop(for, foreach, forever, do-while, while, do-while,), for terminating the execution of a loop. It is always used inside the loop. The break statement ends the loop immediately when it is encountered.

![opppp](https://user-images.githubusercontent.com/110447788/188843715-e92aa11f-f94c-49f8-a001-b9037992d190.png)



**Syntax**:

`break;`

### Example:     
            foreach(array[i])
            if(i==2)begin
            $display("----Calling break----");
            break;
            end
![Untitled Diagram-Page-2 (1)](https://user-images.githubusercontent.com/110447788/188627046-d8a3ecd2-aba0-4c9e-bd9b-8714e81bdddc.jpg)



In the above example, a break statement is used inside the loop which terminates the loop when condition is true. In this break is used at index 2 so that the loop stops at index 2 and comes out of the loop.



**Flowchart:**

![Untitled Diagram-Page-1 drawio (5)](https://user-images.githubusercontent.com/110447788/188305065-221831fc-8e53-48dd-b9de-da445a1a4861.png)





![Untitled Diagram-Page-3 drawio (1)](https://user-images.githubusercontent.com/110447788/188300378-7daf30b0-062b-47c6-b265-bacb850aa0ed.png)

In the above output, break statement is used inside the loop. The output shows the value for index 0 & 1, after this break statement is encountered and display "Calling break"



**lab link** https://github.com/piyushagrawal4578/control-flow/blob/main/break/break.sv

**lab output link** https://github.com/piyushagrawal4578/control-flow/blob/main/break/break_op.log



# Continue

The continue statement is used to skip the current iteration of a loop. We can use the continue statement inside any type of loops such as for, while, and do-while loop. Basically, continue statements are used in situations when we want to continue the loop but do not want the particular iteration in the loop.

Using continue, we can skip the current iteration of a loop and jumps to the next iteration of the loop immediately

**Syntax**:

`continue;
`
###  Example:   
            foreach(array[i])
            begin
            if(i==2)begin
            $display("-----Calling Continue----");
            continue;
            end

In the above example, **continue** statement is used inside the loop that skips the current iteration of a loop. In the following loop **continue** is used at index 2 so that the loop skips the particular iteration at index 2 and goes for the next iteration.    




**Flowchart:**

![Untitled Diagram-Page-1 drawio (6)](https://user-images.githubusercontent.com/110447788/188305077-aca9f33b-5b5c-4c4c-a674-a262c6c6cf7c.png)



![Untitled Diagram-Page-4 drawio (3)](https://user-images.githubusercontent.com/110447788/188300409-2097d70f-2fc7-4105-9a32-d4fc9c24c9af.png)

In the above output, continue statement is used inside the loop. The output shows the value for iterations 0 & 1 and for iteration 2  continue statement is encountered and displays "Calling continue" and after this jumps to the next iteration immediately and prints the value for iterations 3 & 4


**lab link** https://github.com/piyushagrawal4578/control-flow/blob/main/continue/continue.sv

**lab output link** https://github.com/piyushagrawal4578/control-flow/blob/main/continue/continue_sv_op.log

# case 

The case statement allows us to execute the code for the particular case expression. This will give the proper structure for a long code and decrease the complexity of the code also. 
  
 Case statement evaluates a given expression and based on the evaluated value(matching a certain condition), it executes the statements associated with it. Basically, it is used to perform different actions based on different conditions. 
     
A system verilog case statement starts with the case keyword and ends with the endcase keyword. A block of multiple statement must be grouped and be within the begin and end statement.

**Syntax:**The case statement allows us to execute the code for the particular case expression. This will give the proper structure for a long code and decrease the complexity of the code also. 
  
 Case statement evaluates a given expression and based on the evaluated value(matching a certain condition), it executes the statements associated with it. Basically, it is used to perform different actions based on different conditions. 
     
A system verilog case statement starts with the case keyword and ends with the endcase keyword. A block of multiple statement must be grouped and be within the begin and end statement.

**Syntax:**



        case(condition)
        condition_1: Statements ;
        condition_2: Statements ;
        ...........
        conditon_N: Statements;
        default   : Statements;
        endcase

### Example:         
            x = 2'b01;
            case(x)
            00 : $display("Value of x = %0b", x);
            01 : $display("Value of x = %0b",x);
            10 : $display("Value of x = %0b",x);
            11 : $display("Value of x = %0b" ,x);
            default : $display("Value of x is not find");
            endcase

In the above example,  here expression= "x" should match with one of the case items. In this '01' value is given to the x so the case item '01' is match with the expression = 'x'. This will print the value of x = 1


**Flowchart:**

![Untitled Diagram drawio (23)](https://user-images.githubusercontent.com/110447788/188362145-06201cc7-c397-4b46-b399-afb77f1dcc5e.png)



![Untitled Diagram-Page-5 drawio (1)](https://user-images.githubusercontent.com/110447788/188300504-805f8740-4cf9-41c7-be1a-6c50a2986b45.png)

In the above output, the case statement will execute for all conditions and be true for one of the conditions. This will print the Value of x = 1 in the output

**lab link** https://github.com/piyushagrawal4578/control-flow/blob/main/case/case.sv

**lab output link** https://github.com/piyushagrawal4578/control-flow/blob/main/case/case_op.log

### Using of Case statement without default:   
In case statement, default statement is used. The default statement is optional, and there can be only one default statement in a case statement.     
If none of the given case conditions is true, the statement within the default statement is executed.    
Execution will exit the case block without doing anything if none of the items matches the condition and a default statement is not given.

**Syntax:**

            case(condition)  
            condition_1: Statements ;   
            condition_2: Statements ;  
            ...........  
            conditon_N: Statements;  
            endcase  


**Example:**
 
              x = 2'b01;  
              case(x)  
              00 : $display("Value of x = %0b", x);  
              01 : $display("Value of x = %0b",x);  
              10 : $display("Value of x = %0b",x);  
              11 : $display("Value of x = %0b" ,x);  
              endcase  

In the above example, a case statement is used without the default statement. Default statement is used when none of the conditions is true. In this one of the conditions is true and it will print the value of x is '1'    
In this example, if none of the case conditions is true or no default statement is not given then execution will exit the case block without doing anything 

**Flowchart:**

![Untitled Diagram drawio (24)](https://user-images.githubusercontent.com/110447788/188387249-68cd086b-7cd0-4ec8-97cc-5d96d511eeb8.png)

![Untitled Diagram-Page-2 drawio (8)](https://user-images.githubusercontent.com/110447788/188394434-8c70750b-388b-4537-a9d8-f7c7db2f507d.png)

 In the above output, case statement is used without default statement .In this one case condition is true, at the time of execution the output will come to 'Value of x = 1'.If none of the conditions is true or the default statement is not given then the execution will exit the case block without anything.  

**lab link** https://github.com/piyushagrawal4578/control-flow/blob/main/case_default/case_without_default.sv

**lab output link** https://github.com/piyushagrawal4578/control-flow/blob/main/case_default/case_without_default_op.log

### Using of range in case statement with the use of inside statement:    

In this, the range is declared in the case statement with the use of an inside statement.    
If we want to give a range value in a case statement, this will be done with help of an inside statement.

**Syntax:**
         
           case(condition) inside
           condition_1: Statements ;
           condition_2: Statements ;
           ...........
           conditon_N: Statements;
           endcase
 

**Example:**

              unique case(x) inside
              [2:3] : $display("Value of x = %0d", x);
              [4:5] :$display("Value of x = %0d",x);
              [6:9] : $display("Value of x = %0d",x);
              [8:9]  : $display("Value of x = %0d" ,x);
              default : $display("Value of x is not found");
              endcase

In the above example, we are declaring a range in a case statement with the use of **inside** statement. In this, they will get the value from the declared range by the use of an inside statement.

![Untitled Diagram-Page-6 drawio (4)](https://user-images.githubusercontent.com/110447788/188553176-7f10aa14-ce7c-4fb6-beca-acd912dd8fbb.png)

In the above output, the case statement will get executed with the use of inside statement.The case statement will get executed and displays the output 'Value of x = 6'  

**lab link** https://github.com/piyushagrawal4578/control-flow/blob/main/case_range/case_range.sv

**lab output link** https://github.com/piyushagrawal4578/control-flow/blob/main/case_range/case_range_op.log


### Use of Break statement inside the case statement:

the break statement is not allowed to use within the loops. while using a break inside the case statement, an error has occurred.

![Untitled Diagram-Page-4 drawio (4)](https://user-images.githubusercontent.com/110447788/188432824-01ddb873-d877-44d1-b65d-78116d2b6020.png)
 
In the above output, a break statement is used inside the case statement. System Verilog does not allow the use of a break statement inside the case statement.  
In this, an error will occur.

**lab link** https://github.com/piyushagrawal4578/control-flow/blob/main/break_case/break_case.sv

**lab output link** https://github.com/piyushagrawal4578/control-flow/blob/main/break_case/break_case_op.log

**Using of disable keyword to disable the nested loop inside the task**

Using the disable keyword followed by a task will only disable tasks and named blocks.
The disable statement discontinues the execution of a named group of statements. 

**Example:**

            task nes();
            for (int i=1;i<=3;i++)
            begin
            for(int j=1;j<=3;j++)
            begin
            if(i==2)
            begin
            disable nes;
            end
            $display("\t i= %0d , j= %0d ",i,j);
            end
            end
            endtask
            endmodule:nested_loop

In the above example, disable keyword is used to disable the task at a particular iteration. Inside the task, we declared the two nested "for" loops in which we use the if condition to move out from the loops with the use of disable keyword. Inside the task, the 'if' condition has been declared at iteration '2'. At iteration '2' if the condition matches and it will disable the task with the help of disable keyword.



**Output Snap**

The below figure shows the output in which disable keyword is used to disables the task.

![Screenshot (24)](https://user-images.githubusercontent.com/110447788/188873987-430a7984-a3df-4d51-bfa1-2e562f509844.png)

                          Fig - : Output: Using of disable keyword inside the task

**GitHub Lab Code link:** https://github.com/piyushagrawal4578/control-flow/blob/main/nested_loop/nested_loop.sv

**GitHub Lab Output Code:** https://github.com/piyushagrawal4578/control-flow/blob/main/nested_loop/nested_loop_op.log

There are three updates for the case statement in the system Verilog and these are -

1. unique case  
2. unique0 case  
3. priority case  

## 1. unique case

In a unique case, if all the case condition is false, it will display a warning (no match is found for the case statement ) with no error.  
If all the conditions are true or more than one condition is true, it will read the first right or matched case condition and will display the output with one warning and no error.

**Syntax :**

      unique case(condition)
      condition_1: Statements ;
      condition_2: Statements ;
      ............
      conditon_N: Statements;
      endcase

### Example:     
           x = 2'b01;
           unique case(x)
           00 : $display(" Value of x is = %0b", x);
           //01 : $display(" Value of x is = %0b", x);
           10 : $display(" Value of x is = %0b", x);
           11 : $display(" Value of x is = %0b", x);
           endcase
In the above example, the unique case statement is used. Here all the conditions are false, this will print the output with a warning and no error.

**Flowchart:**

![Untitled Diagram-Page-6 drawio (3)](https://user-images.githubusercontent.com/110447788/188300519-a4af7834-91ea-44c9-9f11-c61f7497efbb.png)

In the above output, all the condition is false so the unique case gives a warning with no error.


**lab link** https://github.com/piyushagrawal4578/control-flow/blob/main/unique_case/unique_case.sv

**lab output link** https://github.com/piyushagrawal4578/control-flow/blob/main/unique_case/unique_case_op.log


**Example:**
           
             x = 2'b00;
             unique case(x)
             00 : $display("Value of x is =%0b" , x);
             00 : $display("Value of x is =%0b" , x);
             01 : $display("Value of x is =%0b" , x);
             10  : $display("Value of x is =%0b" , x);
             11  :$display("Value of x is =%0b" , x);
             endcase

In the above example, unique case statement is used. In the unique case, if more than one condition is true, it will read the first right or matched case condition and will display the output with one warning and no error.    
In these two condition is true, at the time of execution this will take the first matched condition and print the value of x = '0' with a warning(no error)

![Untitled Diagram-Page-3 drawio (2)](https://user-images.githubusercontent.com/110447788/188424211-6e39fd47-a153-47be-8154-a808116d2dbb.png)

 
In the above output, a unique case statement is used. In this more than one condition is true, unique case will read the first matched condition and will give the Value of x = '0' with a warning (no error).

**lab link** https://github.com/piyushagrawal4578/control-flow/blob/main/unique2_case/unique_case2.sv

**lab output link** https://github.com/piyushagrawal4578/control-flow/blob/main/unique2_case/unique2_case_op.log


### unique case with default statement

In this, we will use the default statement inside the unique case statement.    
If none of the conditions is true inside the unique case statement then default statement will get executed.

**Syntax:**

           unique case(condition)
           condition_1: Statements ;
           condition_2: Statements ;
           ............
           conditon_N: Statements;
           default :   Statements;
           endcase 

**Example:**

            x = 2'b01;
            unique case(x)
            00 : $display("Value of x is =%0b" , x);
           // 01 : $display("Value of x is =%0b" , x);
            10 : $display("Value of x is =%0b" , x);
            11 : $display("Value of x is =%0b" , x);
            default  :$display("Value of x is =%0b" , x);
            endcase

In the above example, the default statement is used inside the unique case statement.  
In this, if no conditions of the case statement are true then the default statement will get executed.

![Untitled Diagram-Page-5 drawio (2)](https://user-images.githubusercontent.com/110447788/188492977-950cee1a-5762-440c-ba60-fcb911e155ec.png)

In the above output, there is no condition is true inside the case statement, then default statement is get executed and prints the 'Value of x = 1'
in the output.

**lab link**  https://github.com/piyushagrawal4578/control-flow/blob/main/unique_case_default/unique_case_default.sv

**lab output link**  https://github.com/piyushagrawal4578/control-flow/blob/main/unique_case_default/unique_case_default_op.log

## 2. unique0 case

In unique0 case, if all the case condition is false, it will not display a warning with no error.   
If all the conditions are true or more than one condition is true, it will read the first right or matched case condition and will display the output with one warning and no error.

**Syntax :**

       unique0 case(condition)
       condition_1: Statements ;
       condition_2: Statements ;
       ...........
       conditon_N: Statements;
      endcase


### Example:      
            x = 2'b01;
            unique0 case(x)
            00 : $display(" Value of x is = %0b", x);
            01 : $display(" Value of x is = %0b", x);
            10 : $display(" Value of x is = %0b", x);
            11 : $display(" Value of x is = %0b", x);
            01 : $display(" Value of x is = %0b", x);
            endcase

In the above example, unique0 case is used. In these two condition is true and unique0 will read the first right or matched condition and prints the output Value of x = "1" with the warning.

**Flowchart:**

![Untitled Diagram-Page-8 drawio (3)](https://user-images.githubusercontent.com/110447788/188300546-eb50b6e6-a5b8-44a4-94fe-e73f828b8e9a.png)

In the above output, two conditions is true at a time this will make the case statement is not unique, uniquq0 will read the first right matched condition and display the  Value of x is 1 with the warning 


**lab link** https://github.com/piyushagrawal4578/control-flow/blob/main/unique0_case/unique0_case.sv

**lab output link** https://github.com/piyushagrawal4578/control-flow/blob/main/unique0_case/unique0_case_op.log

## 3. priority case  

In this type of case statement, if more than one case condition is true, it will display the output without giving any error with no warning.

**Syntax :**  

             priority case(condition)
             condition_1: Statements ;
             condition_2: Statements ;
             ...........
             conditon_N: Statements;
             endcase

### Example:      
            pqr = 5;
            priority case (pqr)
            5 : $display ("Found to be 5");
            5 : $display ("Again found to be 5");
            7 : $display ("Found to be 7");
            endcase

In the above example, priority case is used. In these two conditions is the right or matched condition so the priority case will read the first right condition and execute it and display the output with no warning and no error.

**Flowchart:**


![Untitled Diagram-Page-9 drawio (4)](https://user-images.githubusercontent.com/110447788/188300570-d5fc26b9-0fac-4499-9cbf-8785c03171f2.png)

In the above output, more than one condition is true. priority case checks the first right matched condition, executes it, and displays the output without warning and error.

**lab link** https://github.com/piyushagrawal4578/control-flow/blob/main/priority_case/priority_case.sv

**lab output link**  https://github.com/piyushagrawal4578/control-flow/blob/main/priority_case/priority_case_op.log          