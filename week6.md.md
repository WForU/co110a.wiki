<h1>RAM512</h1>

```
CHIP RAM512 {
    IN in[16], load, address[9];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux8Way(in=load, sel=address[6..8], a=loada, b=loadb, c=loadc, d=loadd, e=loade, f=loadf, g=loadg, h=loadh);
    RAM64(in=in, load=loada, address=address[0..5], out=outa);
    RAM64(in=in, load=loadb, address=address[0..5], out=outb);
    RAM64(in=in, load=loadc, address=address[0..5], out=outc);
    RAM64(in=in, load=loadd, address=address[0..5], out=outd);
    RAM64(in=in, load=loade, address=address[0..5], out=oute);
    RAM64(in=in, load=loadf, address=address[0..5], out=outf);
    RAM64(in=in, load=loadg, address=address[0..5], out=outg);
    RAM64(in=in, load=loadh, address=address[0..5], out=outh);
    Mux8Way16(a=outa, b=outb, c=outc, d=outd, e=oute, f=outf, g=outg, h=outh, sel=address[6..8], out=out);
}


![](https://github.com/WForU/co110a/blob/master/pictures/ram512.jpg)

```

<h1>RAM 4K</h1>

```
CHIP RAM4K {
    IN in[16], load, address[12];
    OUT out[16];

    PARTS:
    // Put your code here:
    DMux8Way(in=load, sel=address[9..11], a=loada, b=loadb, c=loadc, d=loadd, e=loade, f=loadf, g=loadg, h=loadh);
    RAM512(in=in, load=loada, address=address[0..8], out=outa);
    RAM512(in=in, load=loadb, address=address[0..8], out=outb);
    RAM512(in=in, load=loadc, address=address[0..8], out=outc);
    RAM512(in=in, load=loadd, address=address[0..8], out=outd);
    RAM512(in=in, load=loade, address=address[0..8], out=oute);
    RAM512(in=in, load=loadf, address=address[0..8], out=outf);
    RAM512(in=in, load=loadg, address=address[0..8], out=outg);
    RAM512(in=in, load=loadh, address=address[0..8], out=outh);
    Mux8Way16(a=outa, b=outb, c=outc, d=outd, e=oute, f=outf, g=outg, h=outh, sel=address[9..11], out=out);
}


![](https://github.com/WForU/co110a/blob/master/pictures/ram4k.jpg)


```

<h1>RAM 16K</h1>

```
CHIP RAM16K {
    IN in[16], load, address[14];
    OUT out[16];

    PARTS:
    // Put your code here:
     DMux4Way(in=load,sel=address[12..13],a=a,b=b,c=c,d=d);
    RAM4K(in=in,load=a,address=address[0..11],out=oa);
    RAM4K(in=in,load=b,address=address[0..11],out=ob);
    RAM4K(in=in,load=c,address=address[0..11],out=oc);
    RAM4K(in=in,load=d,address=address[0..11],out=od);
    Mux4Way16(a=oa,b=ob,c=oc,d=od,sel=address[12..13],out=out);
}

```

<h1>PC</h1>

```
CHIP PC {
    IN in[16],load,inc,reset;
    OUT out[16];

    PARTS:
    // Put your code here:
    Inc16(in=PC,out=Incout);
    Mux16(a=PC,b=Incout,sel=inc,out=Muxout1);
    Mux16(a=Muxout1,b=in,sel=load,out=Muxout2);
    Mux16(a=Muxout2,b=false,sel=reset,out=Muxout3);
    Register(in=Muxout3,load=true,out=PC,out=out);
}

```