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

![NOT](https://yangtichu.github.io/co110a/圖/Not.png)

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

![AND](https://yangtichu.github.io/co110a/圖/And.png)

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

![OR](https://yangtichu.github.io/co110a/圖/Or.png)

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

![XOR](https://yangtichu.github.io/co110a/圖/XOr.png)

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

![MUX](https://yangtichu.github.io/co110a/圖/Mux.png)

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

![DMUX](https://yangtichu.github.io/co110a/圖/DMux.png)
