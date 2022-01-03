### alignment
The structure used for test is like:

```
typedef struct image_ {
    int h;
    int w;
    int c;
    char *vals;
}IMAGE;
```

The size of this structure is 24, and the sum of all of these 4 entries is 4+4+4+8=20 < 24.
The "missing" size of 4 is caused by alignment.
That is , the total size of structure should be multiple of 8 (24 = 8*3), which is the largest entry in terms of size.
Then, when entries are stored in order, thinking about putting them in several cells with certain size of 8, the alignment can be like:

```
h(4) w(4)
```

```
c(4)
```

```
vals(8)
```

### code
The main idea for alignment is like this:
```
while (counts<number_of_items) {
        l[counts] = l[counts-1] + sizes_of_items[counts-1];
        if (counts%2!=0 && (sizes_of_items[counts]+sizes_of_items[counts-1])%8!=0) l[counts] = ((l[counts]/8)+1)*8;
        counts++;
}
```
Some picked results:
#### computed by using "->":

```
im:       24
im->h:    28, 0x7f9984c08050, 4
im->w:    28, 0x7f9984c08054, 4
im->c:    1, 0x7f9984c08058, 4
im->vals: 0, 0x7f9984c08060, 8
```

#### computed by shifting address:

```
im->h:    28, 0x7f9984c08050, 4
im->w:    28, 0x7f9984c08054, 4
im->c:    1, 0x7f9984c08058, 4
im->vals: 0x7f9984c08060, 0x7f9984c08060, 8
```

It can be observed that the "distance" between ```c``` and ```vals``` is Ox60-Ox58 = 8 instead of 4. 