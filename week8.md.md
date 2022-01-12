<h1>CPU</h1>

```
Not(in=instruction[15], out=ARun);

    Mux16(a=instruction, b=ALUOut, sel=instruction[15], out=MInst);

    Or(a=ARun, b=instruction[5], out=Are);
    ARegister(in=MInst, load=Are, out=AreOut, out[0..14]=addressM);

    Mux16(a=AreOut, b=inM, sel=instruction[12], out=MinM);

    And(a=instruction[15], b=instruction[4], out=DRun); 
    DRegister(in=ALUOut, load=DRun, out=DreOut);

    ALU(x=DreOut, y=MinM, zx=instruction[11], nx=instruction[10], zy=instruction[9], ny=instruction[8], f=instruction[7], no=instruction[6], out=ALUOut, out=outM, zr=zr, ng=ng);

    And(a=instruction[3], b=instruction[15], out=writeM); 

    And(a=zr, b=instruction[1], out=jeq);   // JGQ
    And(a=ng, b=instruction[2], out=jlt);   // JLT

    Or(a=zr, b=ng, out=J1);
    Not(in=J1, out=J2);
    And(a=J2, b=instruction[0], out=jgt); // JGT

    Or(a=jeq, b=jlt, out=CJ1);
    Or(a=jgt, b=CJ1, out=CJ2);
    And(a=instruction[15], b=CJ2, out=CJ3); 

    PC(in=AreOut, reset=reset, inc=true,load=CJ3,out[0..14]=pc);
}

```
![](https://github.com/WForU/co110a/blob/master/pictures/cpu.jpg)
