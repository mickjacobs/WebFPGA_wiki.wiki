# Chapter 2 - Intro to a verilog module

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
