<h1>NOT GATE</h1>

```
CHIP Not {
    IN in;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=in, b=in, out=out);
}
```

![](https://github.com/WForU/co110a/blob/master/Nandgate.png)

<h1>AND GATE</h1>

```
CHIP And {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
   Nand(a=a, b=b, out=AnandB);
   Not(in=AnandB, out=out);
}
```

![](https://github.com/WForU/co110a/blob/master/nand-gate.png)

<h1>OR GATE</h1>


```

CHIP Or {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in=a, out=na);
    Not(in=b, out=nb);
    Nand(a=na, b=nb, out=out);
}
```

![](https://github.com/WForU/co110a/blob/master/OR%20gate.webp)

<h1>XOR GATE</h1>

```
CHIP Xor {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
   Or(a=a, b=b, out=oab);
    Nand(a=a, b=b, out=nab);
    And(a=oab, b=nab, out=out);
}
```

<h1>MUX GATE</h1>


```
CHIP Mux {
    IN a, b, sel;
    OUT out;

    PARTS:
    // Put your code here:
   Not(in=sel,out=notsel);
    And(a=a,b=notsel,out=out1);
    And(a=b,b=sel,out=out2);
    Or(a=out1,b=out2,out=out);
}
```

![](https://github.com/WForU/co110a/blob/master/Mux%20gate.png)

<h1>DMUX GATE</h1>


```
CHIP DMux {
    IN in, sel;
    OUT a, b;

    PARTS:
    // Put your code here:
    Nand (a=sel, b=sel, out=nsel); //Not

    Nand (a=in, b=nsel, out=c);
    Nand (a=c, b=c, out=a);

    Nand (a=in, b=sel, out=d);
    Nand (a=d, b=d, out=b);
}
```
![](https://github.com/WForU/co110a/blob/master/dmux.png)