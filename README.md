# BOOLEAN_FUNCTION_MINIMIZATION

**AIM:**

To implement the given logic function verify its operation in Quartus using Verilog programming.

F1= A’B’C’D’+AC’D’+B’CD’+A’BCD+BC’D 

F2=xy’z+x’y’z+w’xy+wx’y+wxy

**Equipment Required:**

Hardware – PCs, Cyclone II , USB flasher

**Software – Quartus prime**

**Theory**

**Logic Diagram**

**Procedure**

1.	Type the program in Quartus software.

2.	Compile and run the program.

3.	Generate the RTL schematic and save the logic diagram.

4.	Create nodes for inputs and outputs to generate the timing diagram.

5.	For different input combinations generate the timing diagram.


**Program:**

/* Program to implement the given logic function and to verify its operations in quartus using Verilog programming. 

Developed by:Naveen M

RegisterNumber:212225230198
```
Emodule exp2_0079 (
input A, B, C, D,
output F
) ;
assign F = (~A & ~B & ~C & ~D) |
           (A & ~C & ~D )      |
           (~ B & C & ~ D)     |
           (~ A & B & C & D)   |
           ( B & ~C & D ); 

endmodule

```
**Truth table**





<img width="483" height="292" alt="524694850-23abf19b-7ebe-474a-a27f-02328e48215f" src="https://github.com/user-attachments/assets/ff2acc41-1abb-4ae0-a2f3-b961e56c90e6" />


**RTL realization**

<img width="1492" height="702" alt="649244710-18ef8c2f-f278-487a-bdf2-128b7ef38d51" src="https://github.com/user-attachments/assets/7b1c4f92-849e-44a9-8cc8-19d5cbfb0d61" />





**RTL**
<img width="1483" height="693" alt="649245341-52d9e972-990c-4c07-9e1c-8fe1c0af9db6" src="https://github.com/user-attachments/assets/8ee0309e-ac35-41c2-a33b-de0357a9efb7" />



**Timing Diagram**

<img width="1041" height="586" alt="646675215-e8807e89-dbdd-40c3-a126-ca2fcac681ad" src="https://github.com/user-attachments/assets/ed49cfb0-bd53-4b2f-ae07-9ad21e12e667" />


**Result:**

Thus the given logic functions are implemented using and their operations are verified using Verilog programming.

