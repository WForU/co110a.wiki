<h1>ADD16</h1>

```

CHIP Add16 {
    IN a[16], b[16];
    OUT out[16];

    PARTS:
   // Put you code here:
  FullAdder(a=a[0], b=b[0], c=false, sum=out[0], carry=carry1);
    FullAdder(a=a[1], b=b[1], c=carry1, sum=out[1], carry=carry2);
	FullAdder(a=a[2], b=b[2], c=carry2, sum=out[2], carry=carry3);
	FullAdder(a=a[3], b=b[3], c=carry3, sum=out[3], carry=carry4);
	FullAdder(a=a[4], b=b[4], c=carry4, sum=out[4], carry=carry5);
	FullAdder(a=a[5], b=b[5], c=carry5, sum=out[5], carry=carry6);
	FullAdder(a=a[6], b=b[6], c=carry6, sum=out[6], carry=carry7);
	FullAdder(a=a[7], b=b[7], c=carry7, sum=out[7], carry=carry8);
	FullAdder(a=a[8], b=b[8], c=carry8, sum=out[8], carry=carry9);
	FullAdder(a=a[9], b=b[9], c=carry9, sum=out[9], carry=carry10);
	FullAdder(a=a[10], b=b[10], c=carry10, sum=out[10], carry=carry11);
	FullAdder(a=a[11], b=b[11], c=carry11, sum=out[11], carry=carry12);
	FullAdder(a=a[12], b=b[12], c=carry12, sum=out[12], carry=carry13);
	FullAdder(a=a[13], b=b[13], c=carry13, sum=out[13], carry=carry14);
	FullAdder(a=a[14], b=b[14], c=carry14, sum=out[14], carry=carry15);
	FullAdder(a=a[15], b=b[15], c=carry15, sum=out[15], carry=carry16);
}

```


<h1>FULL ADDER</h1>

```

CHIP FullAdder {
    IN a, b, c;  // 1-bit inputs
    OUT sum,     // Right bit of a + b + c
        carry;   // Left bit of a + b + c

    PARTS:
    // Put you code here:
    HalfAdder(a=a,b=b,sum=outs,carry=outc0);
    HalfAdder(a=c,b=outs,sum=sum,carry=outc1);
    Or(a=outc0,b=outc1,out=carry);
}

```
![](https://github.com/WForU/co110a/blob/master/pictures/Full%20adder.svg.png)

<h1>HALF ADDER</h1>

```

CHIP HalfAdder {
    IN a, b;    // 1-bit inputs
    OUT sum,    // Right bit of a + b 
        carry;  // Left bit of a + b

    PARTS:
    // Put you code here:
    Xor(a=a,b=b,out=sum);
    And(a=a,b=b,out=carry);
}

```

<h1> INC16</h1>

```

CHIP Inc16 {
    IN in[16];
    OUT out[16];

    PARTS:
   // Put you code here:
   HalfAdder(a=in[0], b=true, carry=c1 ,sum=out[0]);
   HalfAdder(a=in[1], b=c1, carry=c2 ,sum=out[1]);
   HalfAdder(a=in[2], b=c2, carry=c3 ,sum=out[2]);
   HalfAdder(a=in[3], b=c3, carry=c4 ,sum=out[3]);
   HalfAdder(a=in[4], b=c4, carry=c5 ,sum=out[4]);
   HalfAdder(a=in[5], b=c5, carry=c6 ,sum=out[5]);
   HalfAdder(a=in[6], b=c6, carry=c7 ,sum=out[6]);
   HalfAdder(a=in[7], b=c7, carry=c8 ,sum=out[7]);
   HalfAdder(a=in[8], b=c8, carry=c9 ,sum=out[8]);
   HalfAdder(a=in[9], b=c9, carry=c10 ,sum=out[9]);
   HalfAdder(a=in[10], b=c10, carry=c11 ,sum=out[10]);
   HalfAdder(a=in[11], b=c11, carry=c12 ,sum=out[11]);
   HalfAdder(a=in[12], b=c12, carry=c13 ,sum=out[12]);
   HalfAdder(a=in[13], b=c13, carry=c14 ,sum=out[13]);
   HalfAdder(a=in[14], b=c14, carry=c15 ,sum=out[14]);
   HalfAdder(a=in[15], b=c15, sum=out[15]);
}

```
![](https://github.com/WForU/co110a/blob/master/pictures/Half_Adder.jpg)
