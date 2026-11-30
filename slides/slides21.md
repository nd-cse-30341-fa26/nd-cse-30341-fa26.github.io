---
title: "Slides 21: File Systems"
description: "File Systems"
author: Peter Bui
keywords: lecture,osp,file systems"
url: https://pnutz.h4x0r.space/courses/cse.30341.fa26/slides21.html
theme: domer-slides
---

<!-- _class: lead -->

# CSE 30341

## File Systems

---

# Questions

<div class="font-large">

1. How is a typical <strong class="info">Unix file system</strong> organized?

2. What exactly is an <strong class="success">inode</strong>?

3. How do we organize the <strong class="warning">data block</strong> section?

</div>

---

# File System: <span class="gold">Overview</span>

We need to use <strong class="primary">data structures</strong> to organize the data on
<strong class="info">disk</strong>:

<br>

<div class="centered">

<img src="static/img/slides21-file-system-overview.svg">

</div>

- Divide <strong class="info">disk</strong> into fixed-sized <strong
  class="warning">blocks</strong> (*usually `4KB`*).

- Use portion of <strong class="info">disk</strong> to store <strong
  class="caution">metadata</strong>.

- Use another portion to store <strong class="success">allocation</strong>
  <strong class="danger">structures</strong>.

- Use final portion to store <strong class="info">filesystem
  information</strong>.

---

# File System: <span class="gold">Organization</span>

<div class="slide-centered">

<img src="static/img/slides21-file-system-organization.svg">

</div>

---

# File System: <span class="gold">Inodes</span>

Every <strong class="info">file system object</strong> is represented by a
<strong class="primary">data structure</strong> called an <strong
class="success">inode</strong>.

<div class="centered">

<br>

<img src="static/img/slides21-file-system-inode.svg">

</div>


---

# File System: <span class="gold">Directories</span>

<strong class="info">Directories</strong> typically contain data in a certain
format to describe their directory entries (<strong
class="hljs-comment">dentries</strong>):

<table class="bordered">
<thead>
    <th class="special-bg">inumber</th>
    <th class="special-bg">reclen</th>
    <th class="special-bg">strlen</th>
    <th class="special-bg">name</th>
</thead>
<tbody>
<tr class="info-bg"><td>5</td><td>4</td><td>2</td><td>.</td></tr>
<tr class="caution-bg"><td>2</td><td>4</td><td>3</td><td>..</td></tr>
<tr class="info-bg"><td>12</td><td>4</td><td>4</td><td>foo</td></tr>
<tr class="caution-bg"><td>13</td><td>4</td><td>4</td><td>bar</td></tr>
<tr class="info-bg"><td>24</td><td>8</td><td>7</td><td>foobar</td></tr>
</tbody>
</table>

---

# File System: <span class="gold">Contiguous Allocation</span>

<div class="columns">

<div>

One way to organize data region is by using <strong class="comment">contiguous
blocks</strong>:

- <strong class="warning">Extents</strong> describe start and length.

- <strong class="success">Easy</strong> and <strong class="success">fast</strong> to access and lookup data.

- <strong class="danger">Difficult</strong> to allocate space.

- <strong class="danger">Fragmentation</strong>.

</div>

<div class="centered">

<br>

<img src="static/img/slides21-file-system-contiguous-allocation.svg">

</div>

</div>

---

# File System: <span class="gold">Linked Allocation</span>

<div class="columns">

<div>

Another way is to use a <strong class="primary">linked list</strong>.

- Each block points to next block.

- <strong class="success">Easy</strong> allocation.

- <strong class="danger">Poor</strong> random access.

- Can use <strong class="caution">file allocation table</strong> to store links.

</div>

<div class="centered">

<br>

<img src="static/img/slides21-file-system-linked-allocation.svg">

</div>

</div>

---

# File System: <span class="gold">Indexed Allocation</span>

<div class="columns">

<div>

Another way is to use a <strong class="comment">pointers</strong> to fixed
sized blocks.

- <strong class="success">Easy</strong> allocation.

- <strong class="success">Good</strong> random access.

- <strong class="danger">Overhead</strong> of pointers.

- Can have <strong class="caution">multiple levels</strong> of pointers.

</div>

<div class="centered">

<br>

<img src="static/img/slides21-file-system-indexed-allocation.svg">

</div>

</div>

---

# File System: <span class="gold">Work Sheet</span> (<i class="muted">1</i>)

Consider a <strong class="info">multi-indexed file system</strong> with a
`32`-bit block address, `4KB` block size, and an inode structure with `4`
direct pointers and `1` indirect pointer:

> What is the **largest disk** this <strong class="info">file system</strong> can use?

<div class="columns-2-1">

<div>

```python
Largest Disk = # of Blocks * Block Size
             = 2^32 * 4 KB
             = 2^32 * 2^12
             = 2^44
             = 16 TB
```

</div>

<div class="centered">

<br>

<img src="static/img/slides21-file-system-work-sheet-1.svg">

</div>

</div>

---

# File System: <span class="gold">Work Sheet</span> (<i class="muted">2</i>)

> What is the **largest file** this <strong class="info">file system</strong> can store?

<div class="columns-2-1">

<div>

```python
Largest File    = Direct Blocks + Indirect Blocks

Direct Blocks   = # of Direct Blocks * Block Size
                = 4 * 4 KB
                = 2^2 * 2^12
                = 2^14
                = 16 KB

Indirect Blocks = # of Indirect Blocks * # of Addresses per Block * Block Size
                = 1 * 4 KB / 4 Bytes * 4 KB
                = 1 * 2^12 / 2^2 * 2^12
                = 2^22
                = 4 MB

Largest File    = 4 MB + 16 KB
```

</div>

<div class="centered">

<br>

<img src="static/img/slides21-file-system-work-sheet-2.svg">

</div>

</div>

---

# File System: <span class="gold">Work Sheet</span> (<i class="muted">3</i>)

> Assuming a disk of `128GB`, how big is the <strong class="danger">free block bitmap</strong>?

```python
Free Block Bitmap Size = Disk Size / Block Size / 8 bits
                       = 128 GB / 4 KB / 8
                       = 2^37 / 2^12 / 2^3
                       = 2^22
                       = 4MB
```

<br>

<div class="alert success-bg centered">

We need an **entry (*bit*)** in our <strong class="danger">free block
bitmap</strong> for each block.

</div>

---

# File System: <span class="gold">Caching and Buffering</span>

Because accessing disk is <strong class="danger">slow</strong>, <strong
class="caution">operating systems</strong> will <strong
class="success">cache</strong> or <strong class="success">buffer</strong>
operations in <strong class="info">main memory</strong>!

- Older systems use a <strong class="warning">fixed-size cache</strong>, while
  modern <strong class="caution">operating systems</strong> use a <strong
  class="success">dynamic partitioning approach</strong>.

- <strong class="warning">Write buffers</strong> can improve performance, but
  they also open the door for <strong class="danger">lost data</strong>
  (<strong class="special">durability</strong> vs <strong
  class="success">performance</strong>).

<div class="alert info-bg centered">

[Linux Ate My RAM](https://www.linuxatemyram.com/)

</div>
