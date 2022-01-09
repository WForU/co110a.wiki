<h1>NOT GATE</h1>

CHIP Not {
    IN in;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=in, b=in, out=out);
}
![](https://github.com/WForU/co110a/blob/master/Nandgate.png)

<h1>AND GATE</h1>

CHIP And {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
   Nand(a=a, b=b, out=AnandB);
   Not(in=AnandB, out=out);
}

![](https://github.com/WForU/co110a/blob/master/nand-gate.png)

<h1>OR GATE</h1>

CHIP Or {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in=a, out=na);
    Not(in=b, out=nb);
    Nand(a=na, b=nb, out=out);
}
![](https://github.com/WForU/co110a/blob/master/OR%20gate.webp)
