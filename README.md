<img src="banner.svg" alt="Arun Manni — independent security researcher" width="100%">

Independent security researcher. I read code until it admits something.

Writeups live at **[arun0x.run](https://arun0x.run)**.

### Published

**CVE-2026-133641** — Apache Struts ([S2-085](https://cwiki.apache.org/confluence/display/WW/S2-085))

A ten-byte request parameter expands into twenty-six million characters through framework
code that applies no digit bound, while the bound it needs sits private in a neighbouring
class. Unauthenticated, remote. Fixed in 7.5.0 and 6.13.0.

[Technical writeup →](https://arun0x.run/archive/struts-unbounded-number-formatting/)

### Building

**[Refutic](https://github.com/pathforgesec/refutic)** — a static analyser aimed at kernel code.
In active development.

---

<sub>Reports and disclosure: see arun0x.run</sub>
