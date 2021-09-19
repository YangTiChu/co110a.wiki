# NOT

```hdl
CHIP Not {
    IN in;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=in, b=in, out=out);
}
```

![NOT](https://raw.githubusercontent.com/wiki/YangTiChu/co110a/NOT.png)

# AND

```hdl
CHIP And {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Nand(a=a, b=b, out=ab);
    Not(in=ab, out=out);
}
```

![AND](https://raw.githubusercontent.com/wiki/YangTiChu/co110a/AND.png)

# OR

```hdl
CHIP Or {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in=a, out=ia);
    Not(in=b, out=ib);
    Nand(a=ia, b=ib, out=out);
}
```

# XOR

```hdl
CHIP Xor {
    IN a, b;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in=a, out=ia);
    Not(in=b, out=ib);
    And(a=a, b=ib, out=aa);
    And(a=ia, b=b, out=bb);
    Or(a=aa, b=bb, out=out);    
}
```

# MUX

```hdl
CHIP Mux {
    IN a, b, sel;
    OUT out;

    PARTS:
    // Put your code here:
    Not(in=sel, out=isel);
    And(a=a, b=isel, out=aa);
    And(a=b, b=sel, out=bb);
    Or(a=aa, b=bb, out=out);
}
```

# DMUX

```hdl
CHIP DMux {
    IN in, sel;
    OUT a, b;

    PARTS:
    // Put your code here:
    Not(in=sel, out=isel);
    And(a=in, b=isel, out=a);
    And(a=in, b=sel, out=b);
}
```
