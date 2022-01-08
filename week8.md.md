[程式碼複製](https://people.duke.edu/~nts9/logicgates/CPU.hdl)

圖片參見nand2tetris PPT

# CPU

```
CHIP CPU {

    IN  inM[16],         // M value input  (M = contents of RAM[A])
        instruction[16], // Instruction for execution
        reset;           // Signals whether to re-start the current
                         // program (reset==1) or continue executing
                         // the current program (reset==0).

    OUT outM[16],        // M value output
        writeM,          // Write to M? 
        addressM[15],    // Address in data memory (of M)
        pc[15];          // address of next instruction

    PARTS:
    Not(in=instruction[15],out=ni);  // 從instruction抓出c當sel
    Mux16(a=outtM,b=instruction,sel=ni,out=i);

    Or(a=ni,b=instruction[5],out=intoA);
    ARegister(in=i,load=intoA,out=A,out[0..14]=addressM);

    And(a=instruction[15],b=instruction[12],out=AorM);
    Mux16(a=A,b=inM,sel=AorM,out=AM);
	
	 
 
 
 ALU(x=D,y=AM,zx=instruction[11],nx=instruction[10],zy=instruction[9],ny=instruction[8],f=instruction[7],no=instruction[6],out=outtM,out=outM,zr=zr,ng=ng);

	And(a=instruction[15],b=instruction[4],out=intoD);
	DRegister(in=outtM,load=intoD,out=D);

	And(a=instruction[15],b=instruction[3],out=writeM);

	Not(in=ng,out=pos);
	Not(in=zr,out=nzr);
	And(a=instruction[15],b=instruction[0],out=jgt); // JGT: if(ALU out > 0) jump
	And(a=pos,b=nzr,out=posnzr);
	And(a=jgt,b=posnzr,out=ld1);

	And(a=instruction[15],b=instruction[1],out=jeq); // JEQ: if(ALU out = 0) jump
	And(a=jeq,b=zr,out=ld2);

	And(a=instruction[15],b=instruction[2],out=jlt); // JLT: if(ALU out < 0) jump
	And(a=jlt,b=ng,out=ld3);

	Or(a=ld1,b=ld2,out=ldt);
	Or(a=ld3,b=ldt,out=ld);

	PC(in=A,load=ld,inc=true,reset=reset,out[0..14]=pc);

}
```

c -> control bit 來自 instruction 

ALU後面是PC的部分，老師上次有講解，但我記不清了，只記得是處理跳躍的部分qwq

![CPU](https://yangtichu.github.io/co110a/圖/CPU.jpg)