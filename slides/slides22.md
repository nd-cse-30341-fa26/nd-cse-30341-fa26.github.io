---
title: "Slides 22: FFS, LFS"
description: "FFS, LFS"
author: Peter Bui
keywords: lecture,osp,file systems,ffs,lfs"
url: https://pnutz.h4x0r.space/courses/cse.30341.fa26/slides22.html
theme: domer-slides
---

<!-- _class: lead -->

# CSE 30341

## FFS, LFS

---

# Questions

<div class="font-large">

1. What <strong class="danger">problem</strong> does <strong
   class="success">FFS</strong> solve and how does it solve it?

2. What <strong class="danger">problem</strong> does <strong
   class="special">LFS</strong> solve and how does it solve it?

</div>

---

# FFS: <span class="gold">Overview</span>

<div class="columns">

<div class="margin-top-0-5">

## <span class="danger">Problem</span>

A <strong class="info">hard drive</strong> is not like <strong
class="comment">random access memory</strong>; <strong
class="danger">seeking</strong> is an expensive operation:

- <strong class="warning">Data blocks</strong> could be spread all over <strong
  class="info">disk</strong> leading to <strong
  class="danger">fragmentaton</strong>.

- Morever, <strong class="warning">data blocks</strong> can be far from <strong
  class="success">inodes</strong>.

</div>

<div class="margin-top-0-5">

## <span class="success">Solution</span>

Make <strong class="primary">file system</strong> aware of <strong
class="info">disk</strong> by organizing <strong class="info">disk</strong>
into <strong class="success">block groups</strong>.

<div class="centered">

<img src="static/img/slides22-ffs-overview.svg">

</div>

<br>

<div class="alert success-bg centered">

Aggregate **related blocks**<br>into **groups**!

</div>

</div>

</div>

---

# FFS: <span class="gold">Block Groups</span>

<div class="columns-2-1">

<div>

Each <strong class="success">block group</strong> contains all necessary
<strong class="primary">file system structures</strong>.

- Multiple copies of the <strong class="info">superblock</strong> allow for
  more reliability.

- Per-group <strong class="success">inode</strong> and <strong
  class="danger">data bitmaps</strong> keep track of which <strong
  class="caution">inodes</strong> and <strong class="warning">data
  blocks</strong>
  are available.

- Most of the <strong class="success">group</strong> consists of <strong
  class="warning">data blocks</strong>.

</div>

<div class="slide-centered">

<img src="static/img/slides22-ffs-block-groups.svg">

</div>

</div>

---

# FFS: <span class="gold">Policies</span>

To take advantage of this new organization, the <strong class="primary">file
system</strong> utilizes the following <strong
class="comment">heuristics</strong>:

- <strong class="special">Directories</strong>: Use <strong
  class="success">block group</strong> with low number of <strong
  class="special">directories</strong> and lots of free <strong
  class="caution">inodes</strong>.

- <strong class="warning">Files</strong>: Allocate <strong class="warning">data
  blocks</strong> in same <strong class="success">block group</strong> as
  <strong class="caution">inode</strong> and place <strong
  class="warning">files</strong> from same <strong
  class="special">directory</strong> in same <strong
  class="success">group</strong> (*for <strong class="warning">large
  files</strong>, only use up to a <strong class="danger">threshold</strong>
  within a <strong class="success">group</strong> before moving to another
  <strong class="success">group</strong>*).

<div class="alert success-bg centered">

**Location, location, location**:<br>*Keep **related stuff** together*!

</div>

---

# FFS: <span class="gold">Legacy</span>

<div class="columns">

<div class="margin-top-0-5">

The core <strong class="success">FFS</strong> concepts are still used in [UFS]
(*BSDs*) and [Ext]{2,3} (*Linux*):

- Still in <strong class="success">widespread production</strong>.

- Slowly been replaced or surpassed by <strong class="primary">B+-Tree based file
  systems</strong>.

[UFS]: https://en.wikipedia.org/wiki/Unix_File_System
[Ext]: https://en.wikipedia.org/wiki/Ext2

</div>

<div class="margin-top-0-5">

## <span class="success">Innovations</span>

- Sub-blocks.
- Parameterized layout.
- Long file names.
- Symbolic links.

</div>

</div>

---

# LFS: <span class="gold">Overview</span>

<div class="columns">

<div class="margin-top-0-5">

## <span class="danger">Problem</span>

<strong class="primary">File systems</strong> do not take advantage of evolution in
<strong class="info">hardware resources</strong> nor do they consider common workloads:

- Larger <strong class="info">main memory</strong>

- <strong class="success">Sequential I/O</strong> better than <strong
  class="danger">random I/O</strong>.

</div>

<div class="margin-top-0-5">

## <span class="success">Solution</span>

<strong class="success">Buffer</strong> updates into a <strong
class="caution">memory segment</strong> and then write <strong
class="caution">segment</strong> to free location on <strong
class="info">disk</strong> when full.

- Aggregates update into a <strong class="caution">single efficient write</strong>.

- Never <strong class="danger">overwrite data</strong> (*always create new blocks*).

---

# LFS: <span class="gold">IMAP and CR</span>

<div class="columns">

<div class="margin-top-0-5">

## <span class="caution">Inode Map</span>

Because data is now all over the <strong class="info">disk</strong>, we now
need a <strong class="primary">data structure</strong> to map our <strong
class="caution">inode numbers</strong> to the <strong class="info">physical
block</strong>.

</div>

<div class="margin-top-0-5">

## <span class="warning">Checkpoint Region</span>

To keep check of these <strong class="caution">inode maps</strong>, we have
fixed regions of <strong class="info">memory</strong> that point to them.

</div>

</div>

<br>

<div class="centered">

<img src="static/img/slides22-lfs-imap-and-cr.svg">

</div>

---

# LFS: <span class="gold">Garbage Collection</span>

<strong class="success">Never overwriting existing</strong> data leads to the
problem of dealing with <strong class="danger">garbage</strong> (*<strong
class="muted">old blocks</strong>*):

<img src="static/img/slides22-lfs-garbage-collection.svg" class="float-right">

1. Periodically read <strong class="danger">old segments</strong>.

2. Determine which blocks are <strong class="success">live</strong>.

3. Write these <strong class="success">live blocks</strong> to new
   <strong class="caution">segments</strong>.

---

# LFS: <span class="gold">Legacy</span>

<div class="columns">

<div class="margin-top-0-5">

Although [LFS](https://en.wikipedia.org/wiki/Log-structured_File_System_(BSD))
was an implementation failure, the ideas live on in new <strong
class="primary">modern file systems</strong>:

- [ZFS](https://en.wikipedia.org/wiki/ZFS)

- [Btrfs](https://en.wikipedia.org/wiki/Btrfs)

- [APFS](https://en.wikipedia.org/wiki/Apple_File_System)

</div>

<div class="margin-top-0-5">

## <span class="success">Innovations</span>

- Heavy empahsis on <strong class="success">write buffering</strong>.

- Uses <strong class="special">copy-on-write</strong>.

- Can use older blocks as <strong class="warning">snapshots</strong>.

</div>

</div>
