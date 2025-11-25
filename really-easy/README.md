<div id="top">

# Write Up for Really Easy

## Tools Used
- radare2

## Solution Steps

1. **Opened the crackme in radare2:** `r2 -A ./simp-password`  
2. **List all the functions :** `afl`

```
    0x00001090    1     10 sym.imp.puts
    0x000010a0    1     10 sym.imp.__stack_chk_fail
    0x000010b0    1     10 sym.imp.printf
    0x000010c0    1     10 sym.imp.strcmp
    0x000010d0    1     10 sym.imp.__isoc99_scanf
    0x000010e0    1     37 entry0
    0x00001110    4     34 sym.deregister_tm_clones
    0x00001140    4     51 sym.register_tm_clones
    0x00001180    5     54 entry.fini0
    0x00001080    1     10 fcn.00001080
    0x000011c0    1      9 entry.init0
    0x00001268    1     13 sym._fini
    0x000011c9    6    159 main
    0x00001000    3     27 sym._init
```
3. **Go to main function:** `s main`
4. **Inspect the c-like code:** `pdc`
```
int main (int argc, char **argv, char **envp) {
    loc_0x000011c9:
        // ICOD XREF from entry0 @ 0x10f8(r)
        push (rbp)
        rbp = rsp
        rsp -= 0x40
        rax = qword fs:[0x28] // elf_shdr
        qword [canary] = rax
        eax = 0
        rax = rip + str.Enter_password: // 0x2004 // "Enter password: "
        rdi = rax     // const char *format // "Enter password: " str.Enter_password:
        eax = 0
        sym.imp.printf () // int printf("Enter password: ")
        rax = s1
        rsi = rax
        rax = rip + str._41s // 0x2015 // "%41s"
        rdi = rax     // const char *format // "%41s" str._41s
        eax = 0
        sym.imp.__isoc99_scanf () // int scanf("%41s")
        rax = s1
        rdx = rip + str.iloveicecream // 0x201a // "iloveicecream"
        rsi = rdx     // const char *s2 // "iloveicecream" str.iloveicecream
        rdi = rax     // const char *s1
        sym.imp.strcmp () // int strcmp("", "iloveicecream")
        v = eax & eax
        if (v) goto loc_0x123e // likely
        goto loc_0x0000122d;
    loc_0x0000123e:
        // CODE XREF from main @ 0x122b(x)
        rax = rip + str.Wrong_try_again. // 0x203e // "Wrong try again."
        rdi = rax     // const char *s // "Wrong try again." str.Wrong_try_again.
        sym.imp.puts () // int puts("Wrong try again")
        
    loc_0x0000124d:
        // CODE XREF from main @ 0x123c(x)
        eax = 0
        rdx = qword [canary]
        rdx -= qword fs:[0x28]
        if (!v) goto loc_0x1266 // unlikely
        goto loc_0x00001261;
        return rax;
    loc_0x0000124d: // orphan
         // CODE XREF from main @ 0x123c(x)
         eax = 0
         rdx = qword [canary]
         rdx -= qword fs:[0x28]
         if (!v) 
         goto loc_0x00001261
    loc_0x00001261: // orphan
         sym.imp.__stack_chk_fail () // void __stack_chk_fail(void)

        return rax;
    loc_0x00001266: // orphan
         // CODE XREF from main @ 0x125f(x)
         leave                    // rsp
         return

        return rax;
}
```
5. **Get the password**
In the c-like code the password we are passing is compared to the string "iloveicecream" using strcmp.
    1.  **Calls the scanf for user input.**
    ```
        rax = rip + str._41s // 0x2015 // "%41s"
        rdi = rax     // const char *format // "%41s" str._41s
        eax = 0
        sym.imp.__isoc99_scanf () // int scanf("%41s")
    ```
    2. **Compare the user input to the password.**
    ```
        rdx = rip + str.iloveicecream // 0x201a // "iloveicecream"
        rsi = rdx     // const char *s2 // "iloveicecream" str.iloveicecream
        rdi = rax     // const char *s1
        sym.imp.strcmp () // int strcmp("", "iloveicecream")
    ```
    3. **Compare the result of comparison.**
    ```
        v = eax & eax
        if (v) goto loc_0x123e // likely
    ```