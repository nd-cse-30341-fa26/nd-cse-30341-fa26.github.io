---
title: "Notebook 21: File Systems"
description: "File Systems"
author: Peter Bui
keywords: lecture,osp,file systems"
url: https://pnutz.h4x0r.space/courses/cse.30341.fa26/notebook21.html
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

We need to use <strong class="primary"> _______________________</strong> to
organize the data on <strong class="info">disk</strong>:

<br>

<div class="centered">

<img src="static/img/slides21-file-system-overview.svg">

</div>

- Divide <strong class="info">disk</strong> into fixed-sized <strong
  class="warning"> _____________</strong> (*usually <b>________</b>*).

- Use portion of <strong class="info">disk</strong> to store <strong
  class="caution"> ______________________</strong>.

- Use another portion to store <strong class="success">
  ______________________</strong>.

- Use final portion to store <strong class="info">
  ________________________</strong>.

---

# File System: <span class="gold">Organization</span>

<div class="slide-centered">

<img src="static/img/slides21-file-system-organization-blank.svg">

</div>

---

# File System: <span class="gold">Inodes</span>

Every <strong class="info">file system object</strong> is represented by a
<strong class="primary">data structure</strong> called an <strong
class="success">inode</strong>.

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

---

# File System: <span class="gold">Work Sheet</span> (<i class="muted">2</i>)

Consider a <strong class="info">multi-indexed file system</strong> with a
`32`-bit block address, `4KB` block size, and an inode structure with `4`
direct pointers and `1` indirect pointer:

> What is the **largest file** this <strong class="info">file system</strong> can store?


---

# File System: <span class="gold">Work Sheet</span> (<i class="muted">3</i>)

Consider a <strong class="info">multi-indexed file system</strong> with a
`32`-bit block address, `4KB` block size, and an inode structure with `4`
direct pointers and `1` indirect pointer:

> Assuming a disk of `128GB`, how big is the <strong class="danger">free block bitmap</strong>?

---

# File System: <span class="gold">Caching and Buffering</span>

Because accessing disk is <strong class="danger">slow</strong>, <strong
class="caution">operating systems</strong> will

<strong class="success"> _____________________________</strong> operations in
<strong class="info">main memory</strong>!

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

---

# Simple File System: <span class="gold">Disk Blocks</span>

<div class="centered margin-top-0-5">

<img src="static/img/slides21-simple-file-system.svg">

</div>

---

# Simple File System: <span class="gold">Format / Mount</span>

<div class="centered margin-top-0-5">

<img src="static/img/slides21-simple-file-system.svg">

</div>

---

# Simple File System: <span class="gold">Debug</span>

<div class="centered margin-top-0-5">

<img src="static/img/slides21-simple-file-system.svg">

</div>

---

# Simple File System: <span class="gold">Create File</span>

<div class="centered margin-top-0-5">

<img src="static/img/slides21-simple-file-system.svg">

</div>

---

# Simple File System: <span class="gold">Load Inode</span>

<div class="centered margin-top-0-5">

<img src="static/img/slides21-simple-file-system.svg">

</div>

---

# Simple File System: <span class="gold">Save Inode</span>

<div class="centered margin-top-0-5">

<img src="static/img/slides21-simple-file-system.svg">

</div>

---

# Simple File System: <span class="gold">Read File</span>

<div class="centered margin-top-0-5">

<img src="static/img/slides21-simple-file-system.svg">

</div>

---

# Simple File System: <span class="gold">Remove File</span> (<i class="muted">Inode</i>)

<div class="centered margin-top-0-5">

<img src="static/img/slides21-simple-file-system.svg">

</div>
