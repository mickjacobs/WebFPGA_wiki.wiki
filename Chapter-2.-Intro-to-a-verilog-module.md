# Chapter 2 - Intro to a verilog module
[TOC]
In this chapter we will introduce you to your first verilog based design using the WebFPGA web site. The basic design unit in verilog is the module structure. All designs have a least one module, most will have multiple modules.

A module defines an input and output list, and some digital logic stuff. 

![](https://github.com/mickjacobs/WebFPGA_wiki/blob/master/diagrams/module.png)

For our first WebFPGA verilog module we will connect the ShastaPlus FPGA board's push button switch to the user yellow LED. This is likely the most simplest verilog module there is. It is assumed you have already tried out your WebFPGA ShastaPlus board with the website, if not see the quick start guide.

Here is a diagram of the module we will create.

![](https://github.com/mickjacobs/WebFPGA_wiki/blob/master/diagrams/module_button_led.png)


Using the verilog code window on WebFPGA site, enter the following.

```verilog
module fpga_top(input WF_BUTTON, output WF_LED);
    
    assign WF_LED = WF_BUTTON;
    
endmodule
```

After typing in the module go ahead and run synthesis and flash the bitstream onto the ShastaPlus.
If everything went well, then pushing the white button on ShastaPlus will turn on the yellow LED.

If you are having any syntax error issues, pay attention to the semi-colons in the above verilog code.

### module syntax

Modules are defined with the keyword **`module`**, and ended with the keyword **`endmodule`**. Note that there isn't a **`;`** after the **`endmodule`**.
The name of the module follows the **`module`** keyword. WebFPGA 1.0 uses **`fpga_top`** for all the top level module names. This helps tell the IDE which module is the top most module. This isn't a verilog requirement, however its a best practice to use the word  **`top`** in the top most module.
After the name is the IO list for the module. These IOs are called signals. Here you list each signal and the direction associated with the signal. The direction reference point is the module, so **`WF_LED`** signal is an output of the module. Also since this in the top most module, **`WF_LED`** is also an output for the FPGA device on the ShastaPlus board. 

As a best practice, WebFPGA examples will always capitalize the signals which will be IOs on the FPGA device. This helps the reviewer understand which signals will become external IOs. Also every dedicated external IO on ShastaPlus will have the prefix **`WF_`**. See ShastaPlus board pinout in Appendix A, for the dedicated signals.

### assign statement

In our block diagram for a module, the center had a cloud of "digital logic stuff". In our module our "stuff" is just the **`assign`** statement. The keyword **`assign`** is used to assign a signal to some digital logic. This logic must be combinational only. So what is combinational logic?  
Combinational logic is a boolean circuit which the results are only dependent on the current inputs. This boils down to not time dependent circuits such as latches, and flip flips which have a clock associated with them. So we can use the boolean operators like, `and, or, xor,`  and `not` to create our logic.  Clock associated logic is refereed to as sequential logic, or time-dependent logic. Combinatorial is sometimes used to mean the same as combinational. See the wiki for more details [Combinational logic wki](https://en.wikipedia.org/wiki/Combinational_logic).

```verilog
assign WF_LED = WF_BUTTON;
```
Our **`assign`** statement takes the present state of the **`WF_BUTTON`** and connects that signal without modification to the **`WF_LED`** output signals. This becomes just a wire! Not a really good use of an FPGA device.  
Let us add some logic to the equation. Change the assignment as shown below. 

```verilog
assign WF_LED = ~WF_BUTTON;
```

The results will show the LED is lite until the button is pushed. We added the **`not`** logic operator, **`~`**. 
What we have done is invert the **`WF_BUTTON`** signal and connected that results to **`WF_LED`** signal.

![](https://github.com/mickjacobs/WebFPGA_wiki/blob/master/diagrams/module_inverter.png)

In summary we have created one of the most simple verilog module there is. Not very fancy but did cover the **`module/endmodule`** and **`assign`** keywords.  In the next chapter will go over other forms of the module keyword. Verilog has evolved over nearly 35 years. Unfortunately examples found on the internet don't automatically update to the most recent methods. This can cause confusion for the beginner looking to learn verilog.