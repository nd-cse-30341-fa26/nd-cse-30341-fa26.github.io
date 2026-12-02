---
title: "Notebook 22: FFS, LFS"
description: "FFS, LFS"
author: Peter Bui
keywords: notebook,osp,file systems,ffs,lfs"
url: https://pnutz.h4x0r.space/courses/cse.30341.fa26/notebook22.html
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
class="danger"> ________________</strong> is an expensive operation:

</div>

<div class="margin-top-0-5">

## <span class="success">Solution</span>

Make <strong class="primary">file system</strong> aware of <strong
class="info">disk</strong> by organizing <strong class="info">disk</strong>
into <strong class="success"> ___________</strong>.

</div>

</div>

---

# FFS: <span class="gold">Block Groups</span>

<div class="columns-2-1">

<div>

Each <strong class="success">block group</strong> contains all necessary
<strong class="primary">file system structures</strong>.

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

- <strong class="special"> ________________</strong>: Use <strong
  class="success">block group</strong> with low number of <strong
  class="special">directories</strong> and lots of free <strong
  class="caution">inodes</strong>.

- <strong class="warning"> ________________</strong>: Allocate <strong
  class="warning">data blocks</strong> in same <strong class="success">block
  group</strong> as <strong class="caution">inode</strong> and place <strong
  class="warning">files</strong> from same <strong
  class="special">directory</strong> in same <strong
  class="success">group</strong> (*for <strong class="warning">large
  files</strong>, only use up to a <strong class="danger">threshold</strong>
  within a <strong class="success">group</strong> before moving to another
  <strong class="success">group</strong>*).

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

<strong class="success"> _________________</strong> updates into a <strong
class="caution"> ______________</strong> and then write it to free location
on <strong class="info">disk</strong> when full.

---

# LFS: <span class="gold">Garbage Collection</span>

<strong class="success">Never overwriting existing</strong> data leads to the
problem of dealing with <strong class="danger">garbage</strong> (*<strong
class="muted">old blocks</strong>*):

<img src="static/img/slides22-lfs-garbage-collection.svg" class="float-right">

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
