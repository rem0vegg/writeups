# HARAHETTAAA | baby

*Welcome to PETIR Regen 2026, fellow reverser! Let's start your journey with a baby-level assembly analysis, please solve this quickly because gengi is tired :3*

**Flag format:** `PETIR{laper(47)}`
**Attachment:** `laper.asm`
**Author:** gengi

**Solution:**

```asm
laper(int):
sub sp, sp, #16
str w0, [sp, #12] // save input to stack
ldr w8, [sp, #12] // load register value to w8
subs w8, w8, #42 // w8 = input - 42
add w8, w8, #2 // w8 = w8 + 2
lsl w0, w8, #1 // w0 = w8 * 2
add sp, sp, #16
ret
```

Written as a math function:

`laper(x) = (x - 40) * 2`
`laper(47) = (47 - 40) * 2`

**Flag:** `PETIR{14}`
