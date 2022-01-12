<h1>FILL</h1>

```


        @8192 
	D=A
	@0
	M=D 
	@24576
	D=M
	@18
	D;JNE 
	@0 
	D=M 
	M=M-1 
	@0
	D;JEQ 
	@16383
	A=D+A
	M=0 
	@8
	0;JMP 
	@0 
	D=M
	M=M-1
	@0
	D;JEQ
	@24576
	A=A-D 
	M=-1 
	@18
	0;JMP 

```
![](https://github.com/WForU/co110a/blob/master/pictures/fill.png)
![](https://github.com/WForU/co110a/blob/master/pictures/filll.png)

<h1>MULTI</h1>

```
M[2] = 0;
int j = M[1];
(LOOP)
    if(j == 0)
        break;
    j = M[0];
    M[2] = M[2] + D;
    M[1] = M[1] - 1;
    j = M[1];
 go to LOOP

```
![](https://github.com/WForU/co110a/blob/master/pictures/multi.png)