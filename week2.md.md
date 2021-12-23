[圖片參考](https://note.com/tango9512357/n/n326875c4c353)

# Not16

```hdl
CHIP Not16 {
    IN in[16];
    OUT out[16];

    PARTS:
    // Put your code here:
    Not(in=in[0],out=out[0]);
    Not(in=in[1],out=out[1]);
    Not(in=in[2],out=out[2]);
    Not(in=in[3],out=out[3]);
    Not(in=in[4],out=out[4]);
    Not(in=in[5],out=out[5]);
    Not(in=in[6],out=out[6]);
    Not(in=in[7],out=out[7]);
    Not(in=in[8],out=out[8]);
    Not(in=in[9],out=out[9]);
    Not(in=in[10],out=out[10]);
    Not(in=in[11],out=out[11]);
    Not(in=in[12],out=out[12]);
    Not(in=in[13],out=out[13]);
    Not(in=in[14],out=out[14]);
    Not(in=in[15],out=out[15]);
}
```

![Not16](https://yangtichu.github.io/co110a/圖/Not16.jpg)

# And16

```hdl
CHIP And16 {
    IN a[16], b[16];
    OUT out[16];

    PARTS:
    // Put your code here:
    And(a=a[0], b=b[0], out=out[0]);
    And(a=a[1], b=b[1], out=out[1]);
    And(a=a[2], b=b[2], out=out[2]);
    And(a=a[3], b=b[3], out=out[3]);
    And(a=a[4], b=b[4], out=out[4]);
    And(a=a[5], b=b[5], out=out[5]);
    And(a=a[6], b=b[6], out=out[6]);
    And(a=a[7], b=b[7], out=out[7]);
    And(a=a[8], b=b[8], out=out[8]);
    And(a=a[9], b=b[9], out=out[9]);
    And(a=a[10], b=b[10], out=out[10]);
    And(a=a[11], b=b[11], out=out[11]);
    And(a=a[12], b=b[12], out=out[12]);
    And(a=a[13], b=b[13], out=out[13]);
    And(a=a[14], b=b[14], out=out[14]);
    And(a=a[15], b=b[15], out=out[15]);
}
```

![And16](https://yangtichu.github.io/co110a/圖/And16.jpg)

# Or16

```hdl
CHIP Or16 {
    IN a[16], b[16];
    OUT out[16];

    PARTS:
    // Put your code here:
    Or(a=a[0], b=b[0], out=out[0]);
    Or(a=a[1], b=b[1], out=out[1]);
    Or(a=a[2], b=b[2], out=out[2]);
    Or(a=a[3], b=b[3], out=out[3]);
    Or(a=a[4], b=b[4], out=out[4]);
    Or(a=a[5], b=b[5], out=out[5]);
    Or(a=a[6], b=b[6], out=out[6]);
    Or(a=a[7], b=b[7], out=out[7]);
    Or(a=a[8], b=b[8], out=out[8]);
    Or(a=a[9], b=b[9], out=out[9]);
    Or(a=a[10], b=b[10], out=out[10]);
    Or(a=a[11], b=b[11], out=out[11]);
    Or(a=a[12], b=b[12], out=out[12]);
    Or(a=a[13], b=b[13], out=out[13]);
    Or(a=a[14], b=b[14], out=out[14]);
    Or(a=a[15], b=b[15], out=out[15]);
}
```

![Or16](https://yangtichu.github.io/co110a/圖/Or16.jpg)

# Mux16

```hdl
CHIP Mux16 {
    IN a[16], b[16], sel;
    OUT out[16];

    PARTS:
    // Put your code here:
    Mux(a=a[0], b=b[0], sel=sel, out=out[0]);
    Mux(a=a[1], b=b[1], sel=sel, out=out[1]);
    Mux(a=a[2], b=b[2], sel=sel, out=out[2]);
    Mux(a=a[3], b=b[3], sel=sel, out=out[3]);
    Mux(a=a[4], b=b[4], sel=sel, out=out[4]);
    Mux(a=a[5], b=b[5], sel=sel, out=out[5]);
    Mux(a=a[6], b=b[6], sel=sel, out=out[6]);
    Mux(a=a[7], b=b[7], sel=sel, out=out[7]);
    Mux(a=a[8], b=b[8], sel=sel, out=out[8]);
    Mux(a=a[9], b=b[9], sel=sel, out=out[9]);
    Mux(a=a[10], b=b[10], sel=sel, out=out[10]);
    Mux(a=a[11], b=b[11], sel=sel, out=out[11]);
    Mux(a=a[12], b=b[12], sel=sel, out=out[12]);
    Mux(a=a[13], b=b[13], sel=sel, out=out[13]);
    Mux(a=a[14], b=b[14], sel=sel, out=out[14]);
    Mux(a=a[15], b=b[15], sel=sel, out=out[15]);
}
```

![Mux16](https://yangtichu.github.io/co110a/圖/Mux16.jpg)

# Or8Way

```hdl
CHIP Or8Way {
    IN in[8];
    OUT out;

    PARTS:
    // Put your code here:
    Or(a=in[0], b=in[1], out=or01);
    Or(a=in[2], b=in[3], out=or02);
    Or(a=in[4], b=in[5], out=or03);
    Or(a=in[6], b=in[7], out=or04);
    Or(a=or01, b=or02, out=or05);
    Or(a=or03, b=or04, out=or06);
    Or(a=or05, b=or06, out=out);
}
```

![Or8Way](https://yangtichu.github.io/co110a/圖/Or8Way.jpg)

# Mux4Way16

```hdl
CHIP Mux4Way16 {
    IN a[16], b[16], c[16], d[16], sel[2];
    OUT out[16];

    PARTS:
    // Put your code here:
    Mux16(a=a, b=b, sel=sel[0], out=mux01);
    Mux16(a=c, b=d, sel=sel[0], out=mux02);
    Mux16(a=mux01, b=mux02, sel=sel[1], out=out);
}
```

![Mux4Way16](https://yangtichu.github.io/co110a/圖/Mux4Way16.jpg)

# Mux8Way16

```hdl
CHIP Mux8Way16 {
    IN a[16], b[16], c[16], d[16],
       e[16], f[16], g[16], h[16],
       sel[3];
    OUT out[16];

    PARTS:
    // Put your code here:
    Mux16(a=a, b=b, sel=sel[0], out=mux01);
    Mux16(a=c, b=d, sel=sel[0], out=mux02);
    Mux16(a=e, b=f, sel=sel[0], out=mux03);
    Mux16(a=g, b=h, sel=sel[0], out=mux04);
    Mux16(a=mux01, b=mux02, sel=sel[1], out=mux05);
    Mux16(a=mux03, b=mux04, sel=sel[1], out=mux06);
    Mux16(a=mux05, b=mux06, sel=sel[2], out=out);
}
```

![Mux8Way16](https://yangtichu.github.io/co110a/圖/Mux8Way16.jpg)

# DMux4Way

```hdl
CHIP DMux4Way {
    IN in, sel[2];
    OUT a, b, c, d;

    PARTS:
    // Put your code here:
    DMux(in=in, sel=sel[1], a=dmux1, b=dmux2);
    DMux(in=dmux1, sel=sel[0], a=a, b=b);
    DMux(in=dmux2, sel=sel[0], a=c, b=d);
}
```

![DMux4Way](https://yangtichu.github.io/co110a/圖/DMux4Way.jpg)

# DMux8Way

```hdl
CHIP DMux8Way {
    IN in, sel[3];
    OUT a, b, c, d, e, f, g, h;

    PARTS:
    // Put your code here:
    DMux(in=in, sel=sel[2], a=abcd, b=efgh);
    DMux(in=abcd, sel=sel[1], a=ab, b=cd);
    DMux(in=efgh, sel=sel[1], a=ef, b=gh);
    DMux(in=ab, sel=sel[0], a=a, b=b);
    DMux(in=cd, sel=sel[0], a=c, b=d);
    DMux(in=ef, sel=sel[0], a=e, b=f);
    DMux(in=gh, sel=sel[0], a=g, b=h);
}
```

![DMux8Way](https://yangtichu.github.io/co110a/圖/DMux8Way.jpg)

# 迪摩根定理證明

![迪摩根證明](https://yangtichu.github.io/co110a/圖/迪摩根證明.jpg)

# 七段顯示器

本人27號(g)

![七段顯示器-g](https://yangtichu.github.io/co110a/圖/七段顯示器-g.jpg)


![七段顯示器g電路](https://yangtichu.github.io/co110a/圖/七段顯示器g電路.jpg)

之前數位邏輯實習畫的

![七段顯示器](https://yangtichu.github.io/co110a/圖/七段顯示器(含relay).png)
