<h1>MEMORY</h1>

```
CHIP Memory {
    IN in[16], load, address[15];
    OUT out[16];

    PARTS:
    // Put your code here:
    Not(in=address[14],out=Nad);
    And(a=address[14],b=load,out=Sload);
    And(a=Nad,b=load,out=Rload);

    RAM16K(in=in,address=address[0..13],load=Rload,out=R);
    Screen(in=in,address=address[0..12],load=Sload,out=S);
    Keyboard(out=kout);

    Mux16(a=S,b=kout,sel=address[13],out=outSk);
    Mux16(a=R,b=outSk,sel=address[14],out=out);
}


```

<h1>COMPUTER</h1>

```
CHIP Computer {

    IN reset;

    PARTS:
    // Put your code here:
    ROM32K(address=pc, out=instruction);
    CPU(inM=memOut, instruction=instruction, reset=reset, outM=outM, writeM=writeM, addressM=addressM, pc=pc);
    Memory(in=outM, load=writeM, address=addressM, out=memOut);
}


```
