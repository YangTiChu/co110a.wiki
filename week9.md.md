[程式碼參考](https://github.com/havivha/Nand2Tetris/blob/master/05/Memory.hdl)

[程式碼複製](https://people.duke.edu/~nts9/logicgates/Computer.hdl)

圖片參見nand2tetris PPT

# Memory

```hdl
CHIP Memory {
    IN in[16], load, address[15];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux4Way(in=load, sel=address[13..14], a=loadram1, b=loadram2, c=loadscreen, d=loadkbd);
    Or(a=loadram1, b=loadram2, out=loadram);
    RAM16K(in=in, load=loadram, address=address[0..13], out=ramout);
    Screen(in=in, load=loadscreen, address=address[0..12], out=scrout);
    Keyboard(out=kbdout);
    Mux4Way16(a=ramout, b=ramout, c=scrout, d=kbdout, sel=address[13..14], out=out);
}
```

![Memory](https://yangtichu.github.io/co110a/圖/Memory.jpg)

# Computer

```hdl
CHIP Computer {

    IN reset;

    PARTS:
    	ROM32K(address=pc,out=instruction);

	CPU(inM=inM,instruction=instruction,reset=reset,outM=outM,writeM=writeM,addressM=addressM,pc=pc);

	Memory(in=outM,load=writeM,address=addressM,out=inM);
}
```

![Computer](https://yangtichu.github.io/co110a/圖/Computer.png)