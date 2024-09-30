## Design
The 20m Band Pass Filter was designed using the Online [MarkiMicrowave](https://markimicrowave.com/technical-resources/tools/lc-filter-design-tool/) tool. <br>
The Filter is a Chebyshev Bandpass filter with shunt First and of 3rd oder.

![image](https://github.com/user-attachments/assets/f7388410-9ebc-413f-9de2-854ad8c8b4c7)

You can output from the MarkiMicrowave tool to LTspice Simulation.

### Ideal Simulation of 20m BP Filter in LTspice

![Image](https://github.com/user-attachments/assets/b059c940-4ae0-4e67-903a-83195bb1521f)


Then the Air Coils get Calculated using the [Air Coil Tool](https://coil32.net/online-calculators/one-layer-coil-calculator.html). 

### Big 2.2uH 
![Image](https://github.com/user-attachments/assets/fec7aa20-8e79-4699-b7e1-06f55d7f850d)

### small 130nH
![Image](https://github.com/user-attachments/assets/62c85398-5fc2-4985-b246-d9b713d13d00)

## Build 
<img src="https://github.com/user-attachments/assets/9ab79ebc-2a8f-4ff2-a031-42d6c9f85661" width=50%>

## Tested with NanoVNA
config in NanoVNA Saver v0.6.4:
S21 graph:

![Image](https://github.com/user-attachments/assets/ebafac80-e0cf-4957-a33c-2a3c810d1a0e)


![Image](https://github.com/user-attachments/assets/3b711448-d48a-4637-ac91-fb85a58c8e81)

markers:

![Image](https://github.com/user-attachments/assets/124bea51-b577-424b-abfb-ee1652be12ea)
